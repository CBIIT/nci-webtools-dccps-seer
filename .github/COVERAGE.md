# Client coverage

The **Test coverage** workflow uploads Vitest coverage to GitHub's built-in
**Code Quality** coverage view using `actions/upload-code-coverage@v1`, following
[GitHub's manual setup guide](https://docs.github.com/en/code-security/how-tos/maintain-quality-code/set-up-code-coverage).
It runs on pushes to `master` and pull requests to `dev` and `master`. It can
also be started from the Actions tab once the workflow is on the default branch.

## GitHub setup and coverage uploads

A repository or organization administrator must enable **Code Quality** for this
repository. GitHub documents this feature for GitHub Team and Enterprise Cloud.
The Code Quality upload uses the automatic `GITHUB_TOKEN`; no separate coverage service or
secret is required.

Vitest produces `client/coverage/cobertura-coverage.xml`. The workflow adjusts its
source paths to repository-relative paths such as `client/src/app/page.jsx`, then
uploads it with language `JavaScript` and label `code-coverage/vitest-client`.
That single report includes both JavaScript and TypeScript source files. PR runs
check out the PR head commit so coverage line numbers match the PR diff.

The test job has only `contents: read`. A separate job downloads the report and
uploads it with `code-quality: write` and `pull-requests: read`. Upload or
processing failures fail that job.
Fork PRs still run tests and save artifacts, but skip the Code Quality upload,
as required by the upload action's permission model.

GitHub uses **the default branch (`master`)** for repository coverage and the PR
comparison baseline. For repository-wide coverage, merge the workflow and suite
into `master` and let the push run upload the baseline. PRs can upload their own
coverage before then, but a default-branch comparison needs the `master` report.

Manual runs on a non-default branch such as `dev` generate reports but skip both
the Code Quality and dashboard uploads. PR runs provide the PR context required
by Code Quality. See the
[upload action's event handling](https://github.com/actions/upload-code-coverage#event-handling).

## Data Studio dashboard

The workflow can also publish successful default-branch coverage measurements
to a private Google Sheet for a multi-repository Data Studio dashboard. See
[Dashboard setup](coverage-dashboard.md) for the monthly history schema, Sheet
configuration, and reporting calculations.

Google authentication uses **Workload Identity Federation (WIF) only**. Configure
the Actions variables `COVERAGE_SHEET_ID`, `COVERAGE_WIF_PROVIDER`, and
`COVERAGE_SERVICE_ACCOUNT`. Grant the authorized GitHub identity
`roles/iam.workloadIdentityUser` on the service account and share the Sheet with
the service account as **Editor**. No JSON key or auth-method selector is required.

The coverage job's `PROGRAM` and `APP` environment values are dashboard grouping
labels, currently `DCCPS` and `Survival Stats Tools`. They are not Google Cloud project
identifiers. Publishing stays disabled until `COVERAGE_SHEET_ID` is configured;
PR and non-default-branch runs do not update the dashboard.

## Actions reports and local use

Open the workflow run's summary to see statement, branch, function, and line
coverage. Download the **client-coverage** artifact, extract it, and open
`index.html` to browse coverage by file. The artifact also contains
`coverage-summary.json`, `lcov.info`, and `cobertura-coverage.xml` and is retained
for 14 days.

Coverage includes JavaScript and TypeScript files under `client/src`, including
untested source files. Vitest excludes test files automatically; TypeScript
declarations are also excluded. There is no minimum coverage threshold yet, but
test failures still fail the job. Reports are published even when tests fail,
provided Vitest can generate them.

This suite covers file-input behavior and sidebar layout/toggling on `master`.
The additional suites on `dev` target features and behavior changes not yet on
`master`; port those with their corresponding application changes.

Branches without Vitest in `client/package.json` explicitly report a skip; they do not install
dependencies or run tests. The workflow always tests the checked-out revision.

Run the suite locally with `npm test -- --run` from `client`.

To reproduce the CI report locally on a branch with the suite, use Node.js 24
and run the following from `client`:

```sh
npm ci
./node_modules/.bin/vitest run --coverage.enabled \
  --coverage.provider=v8 \
  --coverage.include='src/**/*.{js,jsx,ts,tsx}' \
  --coverage.exclude='src/**/*.d.ts' \
  --coverage.reporter=text-summary \
  --coverage.reporter=json-summary \
  --coverage.reporter=html \
  --coverage.reporter=lcov \
  --coverage.reporter=cobertura \
  --coverage.reportsDirectory=coverage \
  --coverage.reportOnFailure
```

Generated reports are written to the already ignored `client/coverage` directory.
The workflow's **Prepare Cobertura report for GitHub** step then normalizes the
XML paths before upload; this does not change coverage counts.
