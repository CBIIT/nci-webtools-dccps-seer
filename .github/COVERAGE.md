# Client coverage

The **Run Tests** workflow uploads Vitest coverage to GitHub's built-in
**Code Quality** coverage view using `actions/upload-code-coverage@v1`, following
[GitHub's manual setup guide](https://docs.github.com/en/code-security/how-tos/maintain-quality-code/set-up-code-coverage).
It runs on pushes to `master` and pull requests targeting `dev` or `master`.
It can also be started from the Actions tab.

## GitHub setup and coverage uploads

A repository or organization administrator must enable **Code Quality** for this
repository. GitHub documents this feature for GitHub Team and Enterprise Cloud.
The Code Quality upload uses the automatic `GITHUB_TOKEN`.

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
comparison baseline. Manual runs on other branches produce test results and
downloadable reports. Same-repository pull requests also upload to Code Quality.
See the
[upload action's event handling](https://github.com/actions/upload-code-coverage#event-handling).

## Data Studio dashboard

After a successful push to `master` or a manual run on `master` or `dev`, JPSurv
passes covered lines, total executable lines, and the measurement time to the
CBIIT reusable publisher. The publisher uses Google Workload Identity Federation
and appends the measurement to the dashboard Sheet. [Dashboard setup](coverage-dashboard.md)
covers repository variables, branch reporting, and how to verify a row.

## Actions reports and local use

Open the workflow run's summary to see test counts and failing test names,
statement, branch, function, and line coverage, and the five files with the most
uncovered lines. It also shows how many files have zero line coverage.
Download the **client-coverage** artifact, extract it, and open
`index.html` to browse coverage by file. The artifact also contains
`coverage-summary.json`, `lcov.info`, and `cobertura-coverage.xml` and is retained
for 14 days.

Coverage includes JavaScript and TypeScript files under `client/src`, including
untested source files. Vitest excludes test files automatically; TypeScript
declarations are also excluded. There is no minimum coverage threshold yet, but
test failures still fail the job. Reports are published even when tests fail,
provided Vitest can generate them.

The workflow tests the checked-out revision and skips the test steps on branches
without Vitest in `client/package.json`.

The baseline suite on `master` covers file input and sidebar layout and toggling.
Additional tests on `dev` may depend on app changes on that branch.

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
