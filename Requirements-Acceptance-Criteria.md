# Acceptance Criteria

Acceptance criteria should be written in a way that can be tested, not just nodded at.

Format:

`Given [context], when [action], then [expected result].`

## Portal Criteria That Need To Exist

These came through most clearly in the original notes and they should stay tied to tests:

- Date range filter includes and excludes readings correctly at the boundaries.
- Site filter returns readings for the selected site only.
- Combined filters work together, not one at a time.
- Cross-site summaries calculate min, max, and average correctly.
- CSV export uses the right headers and values.
- Empty CSV exports return a headers-only file rather than crashing or pretending there is data.

## Example Criteria

### Date Range Filter

- Given readings on both sides of a selected date range, when the user filters by that date range, then only readings inside the range are returned.

### Site Filter

- Given readings from multiple sites, when the user selects one site, then only readings for that site are shown.

### Combined Filtering

- Given readings from multiple sites across multiple dates, when the user applies both site and date filters, then the result set respects both conditions at the same time.

### CSV Export

- Given a filtered dataset, when the user exports it as CSV, then the exported file contains the same filtered rows and the expected headers.
- Given a valid filter that returns no rows, when the user exports it as CSV, then the file still includes headers and returns gracefully.

## Note

P5 leads this area, but the same standard should be used for dashboard, alert, and backend criteria too. If a requirement cannot be checked clearly, it is still underspecified.
