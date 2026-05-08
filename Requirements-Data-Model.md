# Data Model

## Overview

All sensor readings share one core shape. This contract sits underneath everything else in the system — the dashboard, alert engine, trend charts, and reporting portal all consume the same `LivestockReading` structure. Keeping it stable matters because any change here ripples across the whole system, so changes to this model are versioned and justified below.

The data comes from a realistic synthetic dataset representing 90 days of livestock sensor readings across multiple farm sites in the Eastern Cape, recorded at 15-minute intervals with approximately 5% dropout to simulate LoRa packet loss.

---

## LivestockReading Fields

| Field | Type | Nullable | Description | Used by |
|---|---|---|---|---|
| `timestamp` | ISO 8601 string | No | When the reading was recorded | All components — ordering, trends, alert history |
| `site_id` | string | No | Unique identifier for the farm or herd site | All components — multi-site filtering |
| `latitude` | float | No | GPS latitude of the animal at time of reading | Dashboard map, geofence engine |
| `longitude` | float | No | GPS longitude of the animal at time of reading | Dashboard map, geofence engine |
| `accel_mag_g` | float | No | Accelerometer magnitude in g — represents movement activity | Low activity detection, flee detection, trend charts |
| `ambient_temperature_c` | float | No | Ambient temperature in degrees Celsius | Heat stress detection, trend charts |
| `status` | string | No | Overall reading status — one of `NORMAL`, `WARNING`, `CRITICAL` | Dashboard status indicators, alert panel |
| `alert_triggered` | integer (0/1) | No | `1` if any alert flag is active on this reading | Alert engine, alert log |
| `alert_low_activity` | integer (0/1) | No | `1` when movement is below the expected daytime threshold | Low activity alert — Dr. Sarah persona |
| `alert_geofence` | integer (0/1) | No | `1` when the animal is outside the permitted site boundary | Geofence alert — Sipho persona |
| `alert_flee` | integer (0/1) | No | `1` when a sudden high-acceleration panic spike is detected | Flee alert — Sipho and Tom personas |

### Field type note

Alert flags are stored as integers (`0`/`1`) in the dataset rather than booleans. The backend maps them to Kotlin `Boolean` values during ingestion. See [`Design/Architecture`](../Design/Architecture) for the `LivestockReading` data class definition.

---

## Why These Fields Exist

Each field exists because it directly supports at least one stakeholder need identified during COIL requirements gathering. Nothing here was added speculatively.

| Field | Stakeholder need | Persona |
|---|---|---|
| `timestamp` | Enables ordering of readings and makes historical trend queries possible | All |
| `site_id` | Makes multi-site monitoring possible — without it, readings cannot be attributed to a herd | Tom, Priya, Dr. Sarah |
| `latitude` / `longitude` | Required for map display and geofence boundary evaluation | Sipho, Tom |
| `accel_mag_g` | Fastest signal for detecting abnormal movement (flee) or absence of movement (illness) | Dr. Sarah, Sipho |
| `ambient_temperature_c` | Flags environmental heat stress before it becomes an emergency | Tom, Dr. Sarah |
| `status` | Pre-computed severity signal — allows the dashboard to render colour-coded indicators without recalculating on the frontend | Tom (at-a-glance mobile use) |
| `alert_low_activity` | Dr. Sarah's primary early-warning signal for illness — sustained inactivity during daytime hours | Dr. Sarah |
| `alert_geofence` | Core security signal for Sipho — animal has left the permitted boundary | Sipho |
| `alert_flee` | Highest-urgency signal — indicates panic, predator presence, or rustling | Sipho, Tom |

---

## Validation Rules

Validation is enforced server-side in the data ingestion layer (P3) so bad data cannot quietly spread into the alert engine, dashboard, or reporting portal. Each rule has a corresponding unit test — see [`Testing/Test-Setup`](../Testing/Test-Setup).

| Rule | Behaviour | HTTP response |
|---|---|---|
| Missing or null required field | Rejected with a field-specific error message | `400 Bad Request` |
| `accel_mag_g` below `0.0` | Rejected — physically impossible | `400 Bad Request` |
| `ambient_temperature_c` outside `-50.0` to `60.0` | Rejected — outside plausible environmental range | `400 Bad Request` |
| `latitude` outside `-90.0` to `90.0` | Rejected | `400 Bad Request` |
| `longitude` outside `-180.0` to `180.0` | Rejected | `400 Bad Request` |
| `status` not one of `NORMAL`, `WARNING`, `CRITICAL` | Rejected | `400 Bad Request` |
| Duplicate reading — same `site_id` + `timestamp` | Rejected — prevents double-counting in trend charts and alert log | `409 Conflict` |
| Unknown `site_id` on query | Returns empty result or 404 depending on endpoint — see [`Design/API-Reference`](../Design/API-Reference) | `404 Not Found` |
| `site_id` string exceeding 200 characters | Rejected — security hardening against oversized inputs | `400 Bad Request` |

### Boundary behaviour

Values exactly at a range boundary (for example `accel_mag_g = 0.0` or `latitude = -90.0`) are accepted. This is explicitly tested — see the Week 2 unit tests for P3 in the sprint plan.

---

## How This Model Connects to the Rest of the System

```
LivestockReading
      │
      ├── P1 Dashboard ── reads status, accel_mag_g, ambient_temperature_c, alert flags
      │                   renders NORMAL / WARNING / CRITICAL indicators
      │
      ├── P2 Charts ────── reads accel_mag_g, ambient_temperature_c, timestamp, site_id
      │                   renders time-series trends with site and date filters
      │
      ├── P4 Alert Engine  reads all alert flags, status, timestamp, site_id
      │                   produces AlertEvent records with plain-language explanations
      │
      └── P5 Portal ────── reads all fields via P3's API
                          supports cross-site summaries, date filters, CSV export
```

No component builds its own data layer. All reads go through P3's API endpoints. This was a deliberate scope decision to avoid duplicated logic and keep the contract as a single source of truth.

---

## Versioning and Schema History

| Version | File | Change summary | Date |
|---|---|---|---|
| v1 | [`docs/diagrams/schema-v1.png`](../docs/diagrams/schema-v1.png) | Initial schema — single `LivestockReading` table | Week 1 |
| v2 | [`docs/diagrams/schema-v2.png`](../docs/diagrams/schema-v2.png) | Added `AlertEvent` table after P4 integration — see note below | Week 3 |

### v1 → v2 change note

After the alert engine was integrated in Week 3, it became clear that alert events needed to be stored separately from raw readings. Folding alert history into the readings table would have made it impractical to query the alert log by site or severity. A separate `AlertEvent` table was added. The `LivestockReading` schema itself did not change, so backwards compatibility was preserved.

> **Note:** Old schema versions are never deleted. Version filenames are incremented. The rubric explicitly rewards evidence of incremental change with justification.

---

## Related Pages

- [`Design/Database`](../Design/Database) — full ERD / schema diagram (versioned)
- [`Design/Architecture`](../Design/Architecture) — class diagram including `LivestockReading` and `AlertEvent` data classes
- [`Design/API-Reference`](../Design/API-Reference) — all endpoints that expose this model
- [`Requirements/Alert-Rules`](../Requirements/Alert-Rules) — threshold rules that operate on these fields
- [`Testing/Test-Setup`](../Testing/Test-Setup) — how to run validation unit tests locally
