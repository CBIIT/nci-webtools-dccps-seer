# Unit coverage dashboard publishing

The Test coverage workflow can publish coverage measurements to a shared,
private Google Sheet for a multi-repository Data Studio (Looker Studio) report.
It remains disabled until `COVERAGE_SHEET_ID` is configured. Existing GitHub
summaries, HTML artifacts, and Code Quality reporting remain available.

## Data flow and monthly history

Vitest produces `client/coverage/coverage-summary.json`. The publisher reads
`total.lines.covered` and `total.lines.total`: executable lines included in
the coverage configuration, including untested files, not raw source line counts
or statement counts. Successful tests produce `dashboard-record.json` alongside
the other coverage artifacts. A separate job publishes that same run's record;
it does not fetch coverage from other repositories or run npm with Google credentials.

Only successful default-branch push/manual runs publish. PRs and `dev` pushes do
not replace the dashboard snapshot. If the default branch has no Vitest suite,
there is no dashboard measurement until the suite is merged there.

Measurements use `owner/repo|YYYY-MM-01` as the logical repository/month key.
Month is based on measurement time in `COVERAGE_TIMEZONE` (default
`America/New_York`), not upload time. `measured_at` is captured immediately after
coverage generation; it and `published_at` are distinct UTC timestamps.

**Concurrency adjustment to the proposed plan:** publishers append to a raw
`measurements` tab using the Sheets append API rather than reading and replacing
a shared monthly table. This avoids lost updates across repositories. A formula
in `monthly` retains the newest measurement for each repository/month. Repeated
uploads, including retries after ambiguous network failures, can create duplicate
raw rows but never additional logical monthly records. Do not connect the report
to the raw tab: it would double-count runs. Late uploads of older measurements
cannot displace newer measurements. The publisher validates the schema and counts,
retries transient API errors, and fails visibly on permanent publishing errors.

This initial version does not carry forward missing months or backfill old data.
Months without measurements are absent; do not interpret them as zero coverage.
`is_carried_forward` is always false. The raw log grows with CI runs; monitor the
Sheet's size and archive raw history if needed without losing monthly snapshots.

## 1. Create the private Sheet

Enable the Google Sheets API in your Google Cloud project. Create a service
account and share the spreadsheet with its email as **Editor**. Use a dedicated
metrics spreadsheet because Sheets OAuth scope applies at spreadsheet level.

Create two tabs named exactly `measurements` and `monthly`. Paste the following
tab-separated header into cell A1 of **both** tabs (15 columns, A through O):

```text
record_key	month	program	project	repository	branch	covered_lines	total_lines	measured_at	commit_sha	run_id	run_url	published_at	is_carried_forward	run_attempt
```

In `monthly!A2`, paste this formula (comma-separator/US Sheet locale):

```text
=IFNA(SORTN(SORT(FILTER(measurements!A2:O,measurements!A2:A<>""),9,FALSE,11,FALSE,15,FALSE,13,FALSE),9^9,2,1,TRUE),"")
```

The inner sort orders measurements newest first, with run ID, attempt, and
publication time as tie breakers. SORTN mode 2 with the key column as its sort
column selects one record per repository/month. Keep the spill area A2:O empty
on `monthly`. Configure all repositories to use the same reporting timezone.

Before onboarding more repositories, verify in the live Sheet:

1. Two runs for the same repo/month result in two raw rows but one monthly row.
2. A second repo creates another monthly row and preserves the first repo.
3. A later month preserves the previous month; uploading an old record does not
   change a newer record for the same month.
4. Monthly counts match the native Vitest report.

## 2. Configure GitHub Actions

Set these required repository or organization **Actions variables** under
**Settings → Secrets and variables → Actions → Variables**:

- `COVERAGE_SHEET_ID`: the ID between `/d/` and `/edit` in the spreadsheet URL.
  Setting this enables publishing; leave unset until the Sheet/auth setup is ready.
- `COVERAGE_SERVICE_ACCOUNT`: service account email, such as
  `coverage-publisher@your-cloud-project.iam.gserviceaccount.com`.
- `COVERAGE_WIF_PROVIDER`: the full workload identity provider resource name,
  such as `projects/123456789012/locations/global/workloadIdentityPools/github/providers/github`.
  Use the Google Cloud **project number**, followed by your pool ID and provider ID.

Reporting labels are configured in the coverage job's `env` block in
`.github/workflows/coverage.yml`:

- `PROGRAM`: broad dashboard grouping, currently `DCCPS`.
- `APP`: application/project grouping, currently `Survival Stats Tools`.
  Multiple repositories can share this label to roll up their coverage.
- `TZ`: reporting-month IANA timezone, currently `America/New_York`.

The measurement step maps these to the publisher's `COVERAGE_PROGRAM`,
`COVERAGE_PROJECT`, and `COVERAGE_TIMEZONE` environment variables. They do not
need to be duplicated as repository Actions variables.

Program and project are dashboard labels, not Google Cloud project IDs or IAM roles.

Authentication uses **Workload Identity Federation** only:

- Grant the authorized GitHub identity `roles/iam.workloadIdentityUser` on the
  service account. Restrict the provider/binding to intended repository identities
  and default-branch refs. Do not trust arbitrary repositories in the organization.
- Enable the IAM Service Account Credentials API for token generation.
- The publishing job has `id-token: write`; other jobs do not receive that permission.

The workflow generates a short-lived access token with the
`https://www.googleapis.com/auth/spreadsheets` scope. No GitHub App, GitHub PAT,
Drive-wide scope, or domain-wide delegation is needed. Sheet sharing grants the
service account access; a Cloud project IAM role alone does not grant Sheet access.
No auth-method selector or service-account JSON secret is needed. If previously
configured for this workflow, remove the unused `COVERAGE_GOOGLE_AUTH` variable
and `COVERAGE_GOOGLE_CREDENTIALS` secret. The workflow always uses WIF; there is
no variable that needs to be set to the literal value `wif`.

Once the workflow and test suite are on the default branch, manually run it there.
Confirm the **Publish coverage to dashboard Sheet** job succeeds and check the two
tabs. A Google API rejection fails that job without discarding coverage artifacts.

## 3. Connect Data Studio

Use the standard Google Sheets connector, select this spreadsheet and the
**monthly** worksheet, and enable the first row as field names. Keep the Sheet
and report private; GitHub SSO does not govern access to the exported metrics.
Choose report/data-source credentials and viewer permissions deliberately.

- Treat `covered_lines` and `total_lines` as numbers with SUM aggregation.
- Parse the text `month` into a Date field with `PARSE_DATE("%Y-%m-%d", month)`.
- Define coverage as `SUM(covered_lines) / SUM(total_lines)`; format as a percent.
  Do not average repository percentages for project/program totals.
- For current status, filter to one reporting month. Default to the desired
  current/latest month explicitly; summing multiple months is not current coverage.
- Use month on trend charts and program/project/repository as filters.
- Count distinct repositories within the selected month.
- For below-80% count, count distinct repositories conditionally where
  `covered_lines / total_lines < 0.80`, at repository/month grain.
- Display period differences as percentage points (85% minus 80% is +5 pp),
  not relative percent changes. Compare adjacent months at the same grouping.
- Display measurement time separately from publication time so stale data is visible.

Monthly totals include only repositories measured that month. If carry-forward
becomes necessary, add it explicitly while preserving measurement timestamps
and marking carried-forward rows; do not silently imply complete program coverage.

## Reusing this in another application

Copy `.github/scripts/coverage_sheets.py` and adapt its workflow steps. Any runner
that produces Istanbul's JSON summary can use `build` unchanged. For another
format, convert it into `{"total":{"lines":{"covered":80,"total":100}}}` first.
Set that app's job-level project/program labels and default-branch triggers, and point
it at the same Sheet. Different repositories have distinct keys. This schema
supports one coverage scope per repository; multiple independently reported apps
in one repository would require adding an app identifier to the key and schema.

Local publisher checks (no Google credentials required):

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s .github/scripts -p 'test_*.py' -v
```

References: [Google authentication action](https://github.com/google-github-actions/auth),
[Sheets append API](https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets.values/append),
[SORTN](https://support.google.com/docs/answer/7354624),
[Google Sheets connector](https://docs.cloud.google.com/data-studio/connect-to-google-sheets).
