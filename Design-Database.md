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

What has changed and why?
Infrastructure_logs was dropped - Due to team decisions we concluded to lean our focus towards livestock tracking entirely.
Tables were renamed - Livestock_Logs became LivestockReadings and Alert_History became AlertsLog. This improved clarity whilst uplifting kotlin naming conventions.
Derived columns in LivestockReadings - Columns that did not exist in V1 and V2 are now explicit.
> - status - the overall NORMAL/WARNING/CRITICAL verdict for that reading
> - alert_triggered - whether any alert fired
> - alert_low_activity - specifically flags low movement
> - alert_geofence - flags when the animal left its zone
> - alert_flee - flags a high accelerometer spike
AlertsLog fk - added a foreign key in LivestockReadings from AlertsLog, reading_id. This means every alert can be traced back to the exact sensor reading that caused it.
trigger_reason column amended - The single vague trigger_reason column was replaced with two more specific columns: parameter (which sensor triggered it, e.g. "flee") and message (a plain-language explanation, e.g. "High acceleration detected"). This is cleaner and easier to display in the UI.


## What Each Schema Version Should Make Clear

- Tables
- Fields and data types
- Relationships
- Any structural changes from the earlier version

## Maintenance Rule

Do not delete older diagrams. Add the new version and explain what changed. If we lose the history, we also lose the reasoning behind later API and validation choices.
