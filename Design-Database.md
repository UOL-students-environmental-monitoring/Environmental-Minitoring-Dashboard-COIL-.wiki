# Database Diagram

This page tracks the schema versions rather than pretending the schema appeared fully formed.



## Diagram Versions

| Version | File | Notes |
| --- | --- | --- |
| v1 | `coildb-schema-v1.png` | Base COIL database schema exported from `COILDb.pdf` |
| v2 | `coildb-schema-v2.png` | Relationship-labelled schema exported from `COILDb.pdf` |

## v1

This first version shows the core table structure and the main site-to-log relationships.

![COIL database schema v1](coildb-schema-v1.png)

## v2

This second version keeps the same schema shape but makes the foreign-key relationships explicit, which is more useful when explaining how `Sites` connects to the log and alert tables.

![COIL database schema v2](coildb-schema-v2.png)

## v3

This third version matches the latest project backend. 

<img width="617" height="561" alt="COILDb2" src="https://github.com/user-attachments/assets/99faf69a-4232-491c-ac5e-bbbbff41ec8e" />

## Database Schema: Changes from V2 to V3

### Infrastructure_Logs Dropped
Due to team decisions, we concluded to focus entirely on livestock tracking.
The `Infrastructure_Logs` table was removed along with all associated columns
(gate events, fence breach events, vibration sensors).

### Tables Renamed
| V2 Name | V3 Name |
|---|---|
| `Livestock_Logs` | `LivestockReadings` |
| `Alert_History` | `AlertsLog` |

Renaming improved clarity whilst uplifting Kotlin naming conventions.

### Derived Columns Added to LivestockReadings
The following columns did not exist in V2 and are now explicit in V3:

| Column | Description |
|---|---|
| `status` | Overall NORMAL / WARNING / CRITICAL verdict for that reading |
| `alert_triggered` | Whether any alert fired |
| `alert_low_activity` | Specifically flags low movement |
| `alert_geofence` | Flags when the animal left its zone |
| `alert_flee` | Flags a high accelerometer spike |

### AlertsLog Foreign Key
A `reading_id` foreign key was added to `AlertsLog`, referencing `LivestockReadings`.
This means every alert can be traced back to the exact sensor reading that caused it.

### trigger_reason Amended
The single vague `trigger_reason` column was replaced with two more specific columns:

| Column | Example Value |
|---|---|
| `parameter` | `"flee"` - which sensor triggered the alert |
| `message` | `"High acceleration detected"` - plain-language explanation for the UI |


## What Each Schema Version Should Make Clear

- Tables
- Fields and data types
- Relationships
- Any structural changes from the earlier version

## Maintenance Rule

Do not delete older diagrams. Add the new version and explain what changed. If we lose the history, we also lose the reasoning behind later API and validation choices.
