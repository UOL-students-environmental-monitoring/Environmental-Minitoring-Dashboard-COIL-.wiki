# Architecture and Class Diagram

The system is small enough that the architecture should stay easy to follow. If it takes a wall
of explanation to describe the flow, the design is probably starting to drift.

This page documents the overall structural shape of the system, the responsibilities of each
major class, the decisions that shaped that structure, and the version history of the class
diagram. The schema and database layer are documented separately in
[`Design/Database`](../Design/Database).

---

## Architecture Pattern

The system follows a **layered server-rendered architecture**:

- The Ktor backend owns routing, validation, alert evaluation, and data storage
- The frontend is served as static HTML/CSS/JS directly by Ktor — there is no separate
  frontend server or build step
- The frontend communicates with the backend exclusively via the REST API documented in
  [`Design/API-Reference`](../Design/API-Reference)
- No component except P3's backend layer touches the database directly — all data access
  goes through the service layer

This pattern was chosen deliberately over a separate frontend framework (for example React with
a separate dev server) because it reduces operational complexity, avoids a build pipeline, and
keeps the whole system deployable as a single Ktor JAR. The trade-off is that the frontend has
no component model, but that was acceptable for the project scope and the team's familiarity
with vanilla JS.

The decision is recorded in [`Design/Tech-Decisions`](../Design/Tech-Decisions).

---

## High-Level Shape

```text
Browser (Tom / Priya / Sipho / Dr. Sarah)
        │
        │  HTTP requests (GET /readings, GET /alerts, static assets)
        ▼
┌─────────────────────────────────────────┐
│              Ktor Backend               │
│                                         │
│  Routing.kt  ──►  Routes (per feature) │
│                        │                │
│                        ▼                │
│               Services layer            │
│          (ValidationService,            │
│           AlertEngine,                  │
│           ReadingsService)              │
│                        │                │
│                        ▼                │
│            DatabaseConfig + ORM         │
│           (Exposed, H2 / PostgreSQL)    │
│                                         │
│  resources/static/  ──►  HTML pages    │
│  (served by Ktor as static assets)      │
└─────────────────────────────────────────┘
```

No frontend page builds its own data layer. P5 (portal) reuses P3's `/readings` and
`/alerts` endpoints — this is enforced in PR review and recorded as a risk mitigation in
the README.

---

## Repository Structure

```text
/
├── README.md
├── SPRINT PLAN.md
├── docs/
│   ├── Personas.md
│   ├── wireframes/          # Versioned — never deleted
│   └── diagrams/            # schema-v*.png, classes-v*.png
├── frontend/                # stub — static assets live in backend/resources
└── backend/
    ├── gradlew
    ├── build.gradle.kts
    └── src/
        └── main/
            ├── kotlin/com/environmental/
            │   ├── Application.kt       # Ktor entry point, plugin config
            │   ├── Routing.kt           # Registers all route modules
            │   ├── Serialization.kt     # JSON config (kotlinx.serialization)
            │   ├── models/              # Data classes: LivestockReading, Herd, AlertRule, AlertEvent
            │   ├── routes/              # Route handlers per feature (readings, alerts, sites)
            │   ├── services/            # Business logic: ValidationService, AlertEngine
            │   └── database/            # DatabaseConfig, table definitions, Exposed ORM setup
            └── resources/static/
                ├── index.html           # Dashboard (P1)
                ├── trends.html          # Historical trends (P2)
                ├── alerts.html          # Alert log (P4)
                ├── portal.html          # Reporting portal (P5)
                ├── css/
                └── js/
```

---

## Key Classes and Responsibilities

| Class | Package | Owner | Role | Depends on |
|---|---|---|---|---|
| `LivestockReading` | `models` | P3 | Core data shape for sensor readings — maps directly to the `LivestockReading` table | — |
| `Herd` | `models` | P3 | Site/herd-level metadata — name, location, geofence boundary | — |
| `AlertRule` | `models` | P4 | Definition of a threshold rule — field, operator, value, severity | `AlertSeverity` |
| `AlertEvent` | `models` | P4 | A concrete triggered alert — reading that caused it, rule that fired, timestamp, severity | `LivestockReading`, `AlertRule`, `AlertSeverity` |
| `AlertSeverity` | `models` | P4 | Enum: `NORMAL`, `WARNING`, `CRITICAL` | — |
| `AlertEngine` | `services` | P4 | Evaluates a `LivestockReading` against all active `AlertRule`s and writes `AlertEvent`s | `AlertRule`, `AlertEvent`, `AlertSeverity`, `DatabaseConfig` |
| `ValidationService` | `services` | P3 | Validates incoming readings — null checks, range checks, duplicate detection — before any storage or alert evaluation | `LivestockReading` |
| `DatabaseConfig` | `database` | P3 | Configures Exposed ORM, connects H2 (dev) or PostgreSQL (prod), runs schema creation | — |
| `ReadingsService` | `services` | P3 | Handles storage and retrieval of `LivestockReading` records — filtering by site and date range | `DatabaseConfig`, `LivestockReading` |

### Dependency rule

`routes/` depends on `services/`. `services/` depends on `models/` and `database/`. Nothing
in `models/` or `database/` depends on `routes/` or `services/`. This one-way dependency
keeps the layer separation clean and makes it straightforward to unit test services without a
running HTTP server.

---

## Data Flow: Reading Ingestion

The following sequence shows what happens when a new reading arrives, from receipt to alert
evaluation. This is the most important flow in the system — if this goes wrong, the dashboard,
alert panel, and trend charts all become unreliable.

```text
1. POST /readings  →  Routing.kt  →  ReadingsRoute
2. ReadingsRoute calls ValidationService.validate(reading)
   ├── If invalid → return 400 with specific error message (no storage)
   └── If valid  → continue
3. ReadingsRoute calls ReadingsService.store(reading)
4. ReadingsRoute calls AlertEngine.evaluate(reading)
   ├── For each AlertRule: does this reading cross the threshold?
   ├── If yes → AlertEngine writes AlertEvent to database
   └── If no  → nothing logged
5. ReadingsRoute returns 201 Created
```

**Why validation runs before storage:** A reading that fails validation must not reach the
database or the alert engine. If bad data were stored first and rejected later, it would
create a mismatch between the database state and the error response. Validation-first was
an explicit design decision agreed between P3 and P4 in Week 2.

---

## Cross-Team Coordination Points

The P3/P4 boundary is the most important coordination point in the codebase. These are the
explicit contracts that must not change unless both teams agree:

| Contract | Owner | Consumer | What must stay stable |
|---|---|---|---|
| `LivestockReading` data class fields and types | P3 | P4 (`AlertEngine`), P1, P2, P5 | Field names, types, and nullability |
| `AlertSeverity` enum values | P4 | P1 (dashboard status colours), P3 (alert log queries) | Exact strings: `NORMAL`, `WARNING`, `CRITICAL` |
| `GET /readings` response shape | P3 | P2 (charts), P5 (portal) | JSON field names must match data model |
| `GET /alerts` response shape | P4 | P1 (alert panel), P5 (portal) | JSON field names, severity field values |

If any of these change, the update must be recorded in the API Reference and communicated to
all consumers before merging.

---

## Architecture Decisions

### Why a service layer rather than logic in routes

Putting business logic directly in route handlers makes unit testing difficult without spinning
up a full HTTP server. By keeping `ValidationService` and `AlertEngine` as plain Kotlin
classes with no Ktor dependency, they can be tested with standard JUnit tests against
in-memory inputs. This was a deliberate Week 1 decision and has not changed.

### Why static HTML rather than a frontend framework

Evaluated options included React (separate dev server, build step required), Vue (similar
overhead), and vanilla HTML/JS served by Ktor (no build step, single deployable). Given the
team's scope and the five-week timeline, the overhead of a frontend build pipeline was not
worth it. Chart.js via CDN provides enough charting capability for the requirements.
See [`Design/Tech-Decisions`](../Design/Tech-Decisions) for the full evaluation.

### Why H2 in development and PostgreSQL in production

H2 runs in-memory with no installation, which keeps local development and CI fast. PostgreSQL
provides durability and is the standard choice for production deployments. Exposed ORM
abstracts over both with the same query syntax. The switch between environments is handled by
an environment variable in `DatabaseConfig`. See [`Design/Storage-Justification`](../Design/Storage-Justification).

---

## Diagram Version History

| Version | File | Change summary | Reason | Sprint |
|---|---|---|---|---|
| v1 | [`docs/diagrams/classes-v1.png`](../docs/diagrams/classes-v1.png) | Initial backend class view — `LivestockReading`, `Herd`, `AlertRule`, `AlertEvent`, `AlertSeverity` | First structural pass — Week 1 planning | Week 1 |
| v2 | [`docs/diagrams/classes-v2.png`](../docs/diagrams/classes-v2.png) | Added `ReadingsService`, `AlertEngine`, `ValidationService` — service layer separated from models | Week 2 implementation made clear that business logic needed its own layer to be testable | Week 2 |
| v3 | [`docs/diagrams/classes-v3.png`](../docs/diagrams/classes-v3.png) | Added `AlertEvent` relationship to `LivestockReading` — P4 integration required explicit FK reference | P4/P3 integration in Week 3 revealed `AlertEvent` needed a direct reference to the reading that triggered it | Week 3 |

> Old versions are never deleted. Diagram filenames are versioned (v1, v2, v3). The rubric
> explicitly rewards evidence of incremental change with justification.

---

## Related Pages

- [`Design/Database`](../Design/Database) — ERD and schema diagram (versioned)
- [`Design/API-Reference`](../Design/API-Reference) — all endpoints with request/response shapes
- [`Design/Tech-Decisions`](../Design/Tech-Decisions) — tech stack evaluation and justification
- [`Design/Storage-Justification`](../Design/Storage-Justification) — H2 vs PostgreSQL decision
- [`Testing/Test-Setup`](../Testing/Test-Setup) — how to run unit and integration tests locally
- [`Requirements/Data-Model`](../Requirements/Data-Model) — field definitions for `LivestockReading`
