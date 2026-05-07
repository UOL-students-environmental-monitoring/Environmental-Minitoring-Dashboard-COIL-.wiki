# Data Model

All sensor readings share one core shape. Keeping that shape stable matters because the dashboard, alerts, charts, and reporting all depend on the same reading contract.

## LivestockReading Fields

| Field | Type | Description |
| --- | --- | --- |
| `timestamp` | ISO 8601 string | When the reading was recorded |
| `site_id` | string | Unique identifier for the farm or herd site |
| `latitude` | float | GPS latitude |
| `longitude` | float | GPS longitude |
| `accel_mag_g` | float | Accelerometer magnitude showing movement activity |
| `ambient_temperature_c` | float | Ambient temperature in degrees Celsius |
| `status` | string | Current reading status |
| `alert_low_activity` | boolean | `true` when movement is below the expected threshold |
| `alert_geofence` | boolean | `true` when the animal is outside the permitted boundary |
| `alert_flee` | boolean | `true` when a sudden panic-style movement spike is detected |

## Why These Fields Exist

- `timestamp` gives ordering and makes trends possible.
- `site_id` keeps multi-site monitoring sane.
- `latitude` and `longitude` support mapping and geofence logic.
- `accel_mag_g` is the quickest signal for abnormal movement or lack of movement.
- `ambient_temperature_c` helps flag environmental stress.
- The alert booleans make downstream decisions easier and keep UI logic simpler.

## Validation Rules

Validation is enforced by the backend so bad data does not quietly leak through the whole system.

- Null or missing values are rejected with a clear error.
- Out-of-range values are rejected.
- Duplicate readings with the same `site_id` and `timestamp` are rejected.
- Unknown `site_id` values return a `404`.

## Schema Note

Schema diagrams live in the design section and should be versioned rather than overwritten. The wiki should point to the latest version but keep earlier versions visible so design changes can be explained properly.
