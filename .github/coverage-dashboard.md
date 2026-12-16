# JPSurv coverage dashboard

The [Run Tests workflow](workflows/coverage.yml) generates coverage with
Vitest. On successful pushes and manual runs on `master`, its
**Publish coverage to dashboard Sheet** job calls the CBIIT shared publisher.
JPSurv passes the covered and total executable-line counts from
`client/coverage/coverage-summary.json` and the UTC time captured after the
tests. The shared workflow authenticates with Google and appends the measurement.

## Configure the calling repository

Set the following Actions variables in
**Settings → Secrets and variables → Actions → Variables**, or make them
available to JPSurv as CBIIT organization variables.

| Variable | Value |
| --- | --- |
| `COVERAGE_SHEET_ID` | The spreadsheet ID between `/d/` and `/edit` in the shared Sheet URL |
| `COVERAGE_WIF_PROVIDER` | The full Google Workload Identity Federation provider resource name beginning with `projects/` |
| `COVERAGE_SERVICE_ACCOUNT` | The email address of the Google service account with Editor access to the Sheet |

The caller passes `DCCPS` as the `program` label and `Survival Stats Tools` as the
`project` label. Edit those values under `publish-dashboard.with` in
`coverage.yml` to change JPSurv's dashboard grouping.

## Roll out and verify

1. Land `.github/workflows/publish-coverage.yml` and its scripts on `main` in the
   shared repo before merging the JPSurv caller. Keep the existing Actions
   variables available to JPSurv.
2. In JPSurv, open **Actions → Test coverage → Run workflow**, select `master`,
   and check that the dashboard job succeeds. Publishing requires a successful
   test report, a default-branch push or manual run, and `COVERAGE_SHEET_ID`.
3. Find the run's row in the Sheet's `measurements` tab and compare the line
   counts to the Actions run summary. The `monthly` tab should show the newest
   measurement for `CBIIT/nci-webtools-dccps-seer` for that Eastern reporting
   month. Data Studio reads the `monthly` tab.

The [shared publisher guide](https://github.com/CBIIT/nci-webtools-github-actions/blob/main/.github/coverage-dashboard.md)
covers Google IAM, the Sheet schema, and Data Studio. See [Client coverage](COVERAGE.md)
for GitHub Code Quality, downloadable reports, and local Vitest coverage.
