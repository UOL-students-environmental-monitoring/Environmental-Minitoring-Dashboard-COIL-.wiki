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

## What Each Schema Version Should Make Clear

- Tables
- Fields and data types
- Relationships
- Any structural changes from the earlier version

## Maintenance Rule

Do not delete older diagrams. Add the new version and explain what changed. If we lose the history, we also lose the reasoning behind later API and validation choices.
