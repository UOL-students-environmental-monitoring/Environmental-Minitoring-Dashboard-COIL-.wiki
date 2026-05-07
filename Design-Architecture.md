# Architecture And Class Diagram

The system is small enough that the architecture should stay understandable. If we need a wall of explanation to describe the flow, the design is probably drifting.

## High-Level Shape

The main repository is split between:

- A Ktor backend handling routing, validation, alert logic, and storage
- Static frontend pages served directly by Ktor
- Shared API contracts that keep the frontend and backend aligned

## Current Structure

Based on the project repo, the important parts look like this:

```text
/
|- README.md
|- SPRINT PLAN.md
|- docs/
|  |- Personas.md
|  |- wireframes/
|  `- diagrams/
|- frontend/                  # stub
`- backend/
   |- gradlew
   |- build.gradle.kts
   `- src/
      `- main/
         |- kotlin/com/environmental/
         |  |- Application.kt
         |  |- Routing.kt
         |  |- Serialization.kt
         |  |- models/
         |  |- routes/
         |  |- services/
         |  `- database/
         `- resources/static/
            |- index.html
            |- trends.html
            |- alerts.html
            |- portal.html
            |- css/
            `- js/
```

## Key Classes And Responsibilities

| Class | Owner | Role |
| --- | --- | --- |
| `LivestockReading` | P3 | Core data shape for readings |
| `Herd` | P3 | Herd or site-level model |
| `AlertRule` | P4 | Definition of an alert rule |
| `AlertEvent` | P4 | Concrete alert instance |
| `AlertSeverity` | P4 | Severity classification |
| `AlertEngine` | P4 | Evaluates readings against thresholds |
| `ValidationService` | P3 | Protects the system from bad input |
| `DatabaseConfig` | P3 | Configures the persistence layer |

## Diagram Versions

| Version | File | Notes |
| --- | --- | --- |
| v1 | `docs/diagrams/classes-v1.png` | Initial backend class view |

## Design Reminder

P4's alert classes need to stay coordinated with P3's backend structure. If the model and route layers start inventing separate meanings for the same alert, the whole system gets messy very quickly.
