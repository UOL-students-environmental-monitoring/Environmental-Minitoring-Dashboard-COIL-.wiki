# API Reference

This page records the API shape the frontend depends on. If these contracts drift quietly, the dashboard and portal will break in ways that waste everyone's time.

## Endpoints

### `GET /readings`

Returns livestock readings for a herd within an optional date range.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `site` | string | Yes | Site or herd identifier |
| `from` | ISO 8601 | No | Start of date range |
| `to` | ISO 8601 | No | End of date range |

Consumed by:

- P1 dashboard
- P2 charts
- P5 reporting portal

Example response:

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
    "alert_low_activity": false,
    "alert_geofence": false,
    "alert_flee": false
  }
]
```

Common errors:

- `400` for malformed query parameters
- `404` for unknown site IDs

### `GET /alerts`

Returns alerts filtered by herd, severity, or alert type.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `site` | string | No | Filter by site or herd |
| `severity` | string | No | `NORMAL`, `WARNING`, or `CRITICAL` |
| `type` | string | No | `low_activity`, `geofence`, or `flee` |

Consumed by:

- P1 dashboard alert panel
- P4 alerts page

Empty results should return `[]`, not a fake error.

### `GET /sites`

Returns all registered herds and farm sites.

Consumed by:

- P2 for site lists
- P5 for portal filtering

### `GET /*`

Serves static frontend assets through Ktor.

Expected pages:

- `index.html`
- `trends.html`
- `alerts.html`
- `portal.html`

## Contract Reminder

P5 should consume P3's API rather than duplicating backend logic in the frontend. That sounds obvious, but it is exactly the kind of thing that slips in when contracts are not written down properly.
