# Aurelius Security Governance

This repository helps engineering teams answer three questions across GitHub repositories. **Has the code been scanned recently? Which open findings need attention? Where can reviewers find the results?**

A team can run CodeQL successfully and still lack a scan for the branch under review, a database for a particular language, or a link to the system owner. These GitHub Actions, Jenkins libraries and reporting tools address different parts of that problem. Teams choose which checks to run and which results to require before merge.

This fork retains the VA CodeQL tooling and its operating assumptions. It can copy scan evidence to GitHub repositories organized by eMASS system ID. It does not itself submit evidence to eMASS, produce an OSCAL assessment, or establish CMMC, NIST or DFARS compliance.

## Start with the decision you need to make

| Question | What to inspect | What the result means |
| --- | --- | --- |
| Did this change get scanned? | [PR workflow](.github/workflows/codeql-pull-request.yml) and the analysis for the expected commit, ref and language | Confirm the analysis exists for that revision. A recent repository scan alone is insufficient. |
| Should a finding block merge? | [Remediation logic](enforce-code-scanning-remediation/index.js) and the consuming repository’s required checks | With `high`, an open high or critical alert on the supplied ref fails the action. Existing alerts count too. A failed job blocks merge only when repository rules require it. |
| Is evidence missing? | [Scan verification](verify-scans/index.js), then the destination repository | Check language coverage, timestamps, SARIF results and databases separately. A clean result file and a missing result file have different meanings. |
| Who owns the evidence? | The scanned repository’s `.github/emass.json` and [promotion logic](emass-promotion/index.js) | Check the system ID, owner email, allowlist and destination. Passing metadata validation alone does not guarantee promotion. |

## Repository map

The following are separate entry points. A caller must wire them together. Each action name links to its input and runtime contract.

| Action | Implementation and behavior |
| --- | --- |
| [configure-codeql](configure-codeql/action.yml) | The [manager](configure-codeql/manager.js) prepares a workflow branch, seeds missing metadata, opens or reopens an enablement PR and can change GitHub App access. |
| [validate-emass-json](validate-emass-json/action.yml) | The [validator](validate-emass-json/index.js) reads the checked-out metadata file. It accepts a positive integer system ID or `-1` and checks for `@` in the owner email. It does not verify mailbox ownership. |
| [validate-monorepo-access](validate-monorepo-access/action.yml) | [Checks allowlist access](validate-monorepo-access/index.js) for monorepo configuration. |
| [codeql-analysis](codeql-analysis/action.yml) | Composite action that checks out code, initializes CodeQL, runs custom build steps or autobuild, analyzes the requested language and handles artifacts. Database upload defaults to off. |
| [parse-build-steps](parse-build-steps/action.yml) | [Selects a build command](parse-build-steps/index.js) from `.github/codeql.yml`. Review that file as executable input before running with credentials. |
| [upload-database](upload-database/action.yml) | [Bundles and uploads](upload-database/index.js) the CodeQL database to GitHub. A database is separate from the SARIF findings report. |
| [generate-csv](generate-csv/action.yml) | [Converts the first SARIF run](generate-csv/index.js) to CSV. Retain the original SARIF for multi-run reports. Check that the output exists because the error handler logs failures without explicitly failing the action. |
| [verify-codeql-usage](verify-codeql-usage/action.yml) | [Checks one recent CodeQL analysis](verify-codeql-usage/index.js) for a category starting with `ois` and an age of at most seven days. It skips repositories containing [the ignore marker](.github/.emass-repo-ignore), including this fork at the reviewed revision. |
| [enforce-code-scanning-remediation](enforce-code-scanning-remediation/action.yml) | [Queries open code scanning alerts](enforce-code-scanning-remediation/index.js) by ref and severity. Reports violations in a PR comment and fails the check. |
| [verify-scans](verify-scans/action.yml) | [Reviews repositories](verify-scans/index.js) for missing metadata, analyses, databases and outdated CLI versions. It can send mail, update issues and change app access. Its manifest title says “EMASS Promotion.” |
| [emass-promotion](emass-promotion/action.yml) | [Copies eligible recent results and databases](emass-promotion/index.js) to GitHub repositories named `<systemID>-<repo>`. It can create repositories and change branches. |
| [collect-metrics](collect-metrics/action.yml) | The [Go command](collect-metrics/cmd/main.go) updates JSON state. Missing scans or databases count as `NonCompliant` only for otherwise eligible records. Archived, ignored and incomplete records can count as `NotEnabled`. These are tool categories. |

### Jenkins and supporting files

| Location | Purpose |
| --- | --- |
| [Linux](jenkins/shared-libraries/linux/vars/ExecuteCodeQL.groovy) and [Windows](jenkins/shared-libraries/windows/vars/ExecuteCodeQL.groovy) | Jenkins shared libraries build a database and generate SARIF, CSV and a database ZIP. Both default to uploading results. Set `UPLOAD_RESULTS='false'` for local output. Windows checks eMASS metadata. Linux omits that check. Verify upload receipt separately. |
| [.github](.github/) | [Workflows](.github/workflows/), [Jenkins files](.github/jenkins/), [CodeQL settings](.github/codeql-config.yml), [Dependabot](.github/dependabot.yml), [system metadata](.github/emass.json) and the ignore marker. |
| [lib](lib/utils.js) and [utils](utils/) | JavaScript GitHub client helpers and language definitions, plus Go helpers for CodeQL and GitHub. |
| [scripts](scripts/) | [Run the metrics container](scripts/docker-run-collect-metrics.sh) or [retrieve and process workflow logs](scripts/process-logs.sh). Review destinations and credentials before use. |
| [package.json](package.json), [lockfile](package-lock.json), [.eslintrc.yml](.eslintrc.yml), [.eslintignore](.eslintignore) | JavaScript dependencies, bundling commands and lint configuration. |
| [Makefile](Makefile), [go.mod](go.mod), [go.sum](go.sum), [vendor](vendor/) | Go build targets, module identity, dependency checksums and vendored sources. [Git exclusions](.gitignore) govern local build output. |

## Before enabling automation

1. **Check which code actually runs.** The [PR matrix](.github/workflows/codeql-pull-request.yml) calls the local composite action for Go and JavaScript on three runner types with two configuration variants. Confirm runner availability. The composite calls VA-hosted build parsing and database upload actions at `@main`. The [usage workflow](.github/workflows/required-workflow-verify-codeql-usage.yml) also calls VA upstream. Local edits to those helpers do not change the external actions.
2. **Check destinations.** The metrics manifest pulls a VA-hosted container. The Makefile’s `docker` target includes a push to that namespace. Review image ownership, action revisions, GitHub App installations, mail recipients and evidence access before connecting real repositories. Use synthetic data in an isolated repository for the first run.
3. **Verify outcomes.** Match the commit and language to the analysis, confirm the expected files arrived, and test a passing and failing threshold with sample data. Check for skipped jobs and ignored repositories before treating green checks as evidence.

## Local development

From the repository root, use Node.js with npm and Go 1.22 as declared in [go.mod](go.mod). To check JavaScript syntax and compile the metrics command without invoking the actions or publishing an image, run these commands in Bash.

```bash
for entry in */index.js; do node --check "$entry" || exit 1; done
go build -mod=vendor -o bin/collect-metrics ./collect-metrics/cmd
```

For JavaScript changes, run `npm ci` followed by `npm run build` in a clean checkout. Review the resulting diff. The ten JavaScript manifests execute `dist/index.js`, while the root build rebuilds only nine bundles. It omits `generate-csv`, which declares Node 16 while the others declare Node 20. Check source and bundle together before release. The root package has no `npm test` script.

## Provenance

[Source baseline](https://github.com/Aureliustech-talentsolution/aurelius-security-governance/tree/31e14bd78352a51be154644d45cafaee0d2e8392) · [VA CodeQL Tools](https://github.com/department-of-veterans-affairs/codeql-tools) · [MIT license](LICENSE), copyright 2023 GitHub Expert Services. Review third-party dependency licenses separately.
