# JPSurv coverage dashboard

The [Run Tests workflow](workflows/coverage.yml) generates coverage with
Vitest. On successful pushes to `master` and manual runs on `master` or `dev`, its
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

1. Update the Sheet's `monthly` formula and add `monthly_by_branch` using the
   [shared setup guide](https://github.com/CBIIT/nci-webtools-github-actions/blob/main/.github/coverage-dashboard.md#jpsurv-branch-tracking).
   The live dashboard uses `monthly` for JPSurv's `master` results. Use
   `monthly_by_branch` to compare `master` and `dev`.
2. Land the shared publisher on `main` and bring the caller change to JPSurv's
   `master` and `dev` branches. Keep the existing Actions variables available.
   If the Google WIF provider restricts branch refs, allow manual runs on
   `refs/heads/dev` for JPSurv in its attribute condition.
3. In JPSurv, open **Actions → Run Tests → Run workflow**. Run it on both
   `master` and `dev` and check that the **Publish coverage to dashboard Sheet**
   job succeeds for each. The job needs a successful test report and
   `COVERAGE_SHEET_ID`.
4. Compare each Actions summary with its row in `measurements`. For runs in the
   same Eastern reporting month, check that `monthly_by_branch` shows both
   branches and `monthly` shows JPSurv's `master` row.

The [shared publisher guide](https://github.com/CBIIT/nci-webtools-github-actions/blob/main/.github/coverage-dashboard.md)
covers Google IAM, the Sheet schema, and Data Studio. See [Client coverage](COVERAGE.md)
for GitHub Code Quality, downloadable reports, and local Vitest coverage.
