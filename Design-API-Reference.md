Api reference · MD
Copy

# API Reference
 
This page records every endpoint the frontend depends on. If these contracts drift quietly,
the dashboard and portal will break in ways that are awkward to diagnose and expensive to fix.
 
All endpoints are implemented in the Ktor backend. The frontend communicates only through
these endpoints — no component builds its own data layer. This is enforced in PR review and
documented as a risk mitigation in the README.
 
Related pages:
- [`Requirements/Data-Model`](../Requirements/Data-Model) — field definitions for all response shapes
- [`Design/Architecture`](../Design/Architecture) — how routes, services, and the database layer fit together
- [`Requirements/Alert-Rules`](../Requirements/Alert-Rules) — threshold rules that produce the alerts this API exposes
---
 
## Endpoints
 
### `GET /readings`
 
Returns livestock sensor readings for a herd within an optional date range.
 
| Parameter | Type | Required | Description |
|---|---|---|---|
| `site` | string | Yes | Site or herd identifier — must match a registered `site_id` |
| `from` | ISO 8601 string | No | Start of date range (inclusive) |
| `to` | ISO 8601 string | No | End of date range (inclusive) |
 
**Consumed by:** P1 dashboard (current readings panel), P2 charts (historical trends),
P5 reporting portal (filtered export)
 
**Example request:**
```
GET /readings?site=yorkshire-herd-a&from=2025-04-24T00:00:00Z&to=2025-05-01T23:59:59Z
```
 
**Example response — 200 OK:**
```json
[
  {
    "timestamp": "2025-05-01T08:00:00Z",
    "site_id": "yorkshire-herd-a",
    "latitude": 53.9576,
    "longitude": -1.0827,
    "accel_mag_g": 0.3,
    "ambient_temperature_c": 18.5,
    "status": "NORMAL",
    "alert_triggered": 0,
    "alert_low_activity": 0,
    "alert_geofence": 0,
    "alert_flee": 0
  }
]
```
 
**Empty result:** Returns `[]` — not a 404. An empty result for a valid site with no
readings in the requested range is a valid response, not an error.
 
**Error responses:**
 
| Code | Condition | Response body |
|---|---|---|
| `400` | Missing required `site` parameter | `{ "error": "site parameter is required" }` |
| `400` | Malformed `from` or `to` timestamp | `{ "error": "invalid date format — use ISO 8601" }` |
| `400` | `from` is after `to` | `{ "error": "from must be before to" }` |
| `404` | Unknown `site_id` | `{ "error": "site not found: {site}" }` |
| `500` | Unexpected server error | `{ "error": "internal server error" }` — no stack trace exposed |
 
**Persona justification:**
- Tom needs the most recent reading per site when the dashboard loads — P1 calls this with no date
  range to get the latest record
- Priya needs filtered historical exports — P5 calls this with `from` and `to` to populate
  the reporting portal
- Dr. Sarah needs 7-day lookbacks per herd — P2 calls this with a 7-day window per site
---
 
### `GET /alerts`
 
Returns alert events filtered by herd, severity, and/or alert type.
 
| Parameter | Type | Required | Description |
|---|---|---|---|
| `site` | string | No | Filter by site or herd identifier |
| `severity` | string | No | One of `NORMAL`, `WARNING`, `CRITICAL` |
| `type` | string | No | One of `low_activity`, `geofence`, `flee` |
 
**Consumed by:** P1 dashboard alert panel, P4 alerts page, P5 reporting portal
 
**Example request:**
```
GET /alerts?site=yorkshire-herd-a&severity=CRITICAL&type=flee
```
 
**Example response — 200 OK:**
```json
[
  {
    "id": "a1b2c3d4",
    "timestamp": "2025-05-01T02:14:00Z",
    "site_id": "yorkshire-herd-a",
    "alert_type": "flee",
    "severity": "CRITICAL",
    "latitude": 53.9576,
    "longitude": -1.0827,
    "plain_language_message": "A sudden movement spike has been detected at yorkshire-herd-a. This may indicate a predator threat or disturbance. Check the area immediately.",
    "reading_id": "r9x8y7z6"
  }
]
```
 
**Empty result:** Returns `[]` — not a 404 and not a blank response. An empty array is the
correct response when no alerts match the filter. The P1 dashboard alert panel handles `[]`
by showing "No active alerts."
 
**Error responses:**
 
| Code | Condition | Response body |
|---|---|---|
| `400` | Invalid `severity` value | `{ "error": "severity must be one of NORMAL, WARNING, CRITICAL" }` |
| `400` | Invalid `type` value | `{ "error": "type must be one of low_activity, geofence, flee" }` |
| `404` | Unknown `site_id` | `{ "error": "site not found: {site}" }` |
| `500` | Unexpected server error | `{ "error": "internal server error" }` — no stack trace exposed |
 
**Persona justification:**
- Sipho needs all CRITICAL alerts visible immediately — the P4 alerts page calls this with no
  filters on load, sorted CRITICAL first
- Dr. Sarah needs health-only filtering — P4 alerts page calls this with `type=low_activity`
  when the health filter is active
- P5 portal consumes this endpoint for cross-site alert summaries — no separate alert data
  layer is built in the portal
---
 
### `GET /sites`
 
Returns all registered herds and farm sites with their metadata.
 
No parameters required.
 
**Consumed by:** P2 (site list and chart filter dropdown), P5 (portal site filter)
 
**Example response — 200 OK:**
```json
[
  {
    "site_id": "yorkshire-herd-a",
    "display_name": "Yorkshire Herd A",
    "latitude": 53.9576,
    "longitude": -1.0827,
    "geofence_radius_m": 500
  }
]
```
 
**Error responses:**
 
| Code | Condition | Response body |
|---|---|---|
| `500` | Unexpected server error | `{ "error": "internal server error" }` |
 
**Note:** This endpoint is used to populate filter dropdowns on page load. It needs to respond
quickly — no heavy joins or aggregations.
 
---
 
### `GET /*`
 
Serves static frontend assets directly through Ktor from `resources/static/`.
 
| Path | Page | Owner |
|---|---|---|
| `/` or `/index.html` | Live dashboard — current readings, status indicators, active alerts | P1 |
| `/trends.html` | Historical trends — time-series charts, site and date filters | P2 |
| `/alerts.html` | Alert log — full alert history, severity and type filters | P4 |
| `/portal.html` | Reporting portal — cross-site summaries, CSV export | P5 |
 
No dynamic routing is involved. All page logic runs in the browser through vanilla JS calling
the endpoints above.
 
---
 
## Contract Rules
 
These rules are agreed across all team members and enforced in PR review:
 
1. **P5 must not duplicate backend logic.** The reporting portal consumes `GET /readings`
   and `GET /alerts` from P3 and P4 respectively. It does not build its own data layer or
   query the database directly. This is a risk identified in the README and mitigated by PR
   review.
2. **Field names in responses must match the Data Model.** If a field is renamed in the
   backend, the API Reference and Data Model must be updated in the same PR. Silently
   renaming fields breaks every frontend consumer simultaneously.
3. **Error responses always return JSON, never raw exceptions.** A stack trace in a 500
   response exposes implementation details and breaks frontend JSON parsing. All unhandled
   errors are caught at the route level and returned as `{ "error": "..." }`.
4. **Empty results return `[]`, not 404.** A valid site with no readings in a date range
   is not an error — it is a valid empty state. 404 is reserved for unknown resource
   identifiers only.
5. **`severity` values are always uppercase.** `CRITICAL`, `WARNING`, `NORMAL` — never
   lowercase or mixed case. The frontend CSS classes and ARIA labels depend on exact string
   matching.
---
 
## Version History
 
| Version | Change | Reason | Sprint |
|---|---|---|---|
| v1 | Initial endpoints: `GET /readings`, `GET /sites` | Week 1 planning — core data contract agreed with P1, P2 | Week 1 |
| v2 | Added `GET /alerts` with `site` and `severity` filters | P4 alert engine implemented — P1 needed alert panel endpoint | Week 2 |
| v3 | Added `type` filter to `GET /alerts` | Dr. Sarah persona review identified need to filter by alert type independently of severity | Week 4 |
| v4 | Added `plain_language_message` field to alert response | UX test 1 found that the frontend was constructing copy from raw field names — moved copy responsibility to the backend | Week 4 |
 
> This version history is kept here rather than relying on git blame alone so the reason for
> each change is visible without reading commit messages. Old versions of the contract are
> not deleted — they are recorded here so the evolution of the API stays auditable.
 
---
 
## Related Pages
 
- [`Requirements/Data-Model`](../Requirements/Data-Model) — field types, validation rules, nullability
- [`Requirements/Alert-Rules`](../Requirements/Alert-Rules) — threshold rules that produce `AlertEvent` records
- [`Design/Architecture`](../Design/Architecture) — how endpoints are wired to services and the database
- [`Design/Alert-Design`](../Design/Alert-Design) — plain-language copy rules for alert messages
- [`Testing/Test-Setup`](../Testing/Test-Setup) — how to run API integration tests locally
