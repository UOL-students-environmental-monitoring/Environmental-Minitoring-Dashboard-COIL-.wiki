[COIL Summary & Scope]
 
> Owners: All team members | Created: Week 1
 
This project is a full-stack environmental monitoring system for livestock farm management, built as part of the COMP2850 COIL (Collaborative Online International Learning) programme.
 
The system monitors conditions critical to livestock welfare — GPS location, accelerometer-based movement activity, and ambient temperature — across multiple herds and farm sites. It surfaces real-time readings, historical trends, severity-graded alerts, and a reporting portal with CSV export.
 
Agreed environmental focus: Livestock welfare monitoring (heat stress, low activity, geofence breaches, flee events)
 
Key stakeholders:

• Tom Hargreaves — farmer needing at-a-glance field-ready information (see [Personas](#requirementspersonas))

• Priya Nair — field officer needing multi-site oversight and reporting (see [Personas](#requirementspersonas))

• Sipho Nkosi — security manager needing real-time breach and flee alerts (see [Personas](#requirementspersonas))

• Dr. Sarah van de Merwe — veterinarian needing health-focused trend data (see [Personas](#requirementspersonas))
 
Scope contributions by role:
• P1 — dashboard scope (live readings panel, status indicator, mobile layout)
• P2 — charting scope (metrics charted, time ranges, library choice)
• P3 — data scope (sensor fields, storage, validation, API)
• P4 — alert scope (threshold rules, severity levels, alert types)
• P5 — reporting scope (filters, summaries, CSV export)
 
Tech stack summary:
 
| Layer | Technology |
|-------|-----------|
| Backend | Kotlin + Ktor + Gradle |
| Frontend | HTML / CSS / JavaScript (ES Modules) — served by Ktor as static assets |
| Charts | Chart.js (CDN) |
| Database | H2 in-memory (dev) / PostgreSQL (prod) via Exposed ORM |
| Linting | Detekt + KtLint |
| CI/CD | GitHub Actions |
| Testing | JUnit |
| Accessibility | WCAG 2.1 Level AA — axe / WAVE every sprint |

---
 
## [Data Model]
 
> Owner: P3 (Data Management & Validation) | Created: Week 1
 
All sensor readings share a common data shape. The following fields are present on every LivestockReading:
 
| Field | Type | Description |
|-------|------|-------------|
| timestamp | ISO 8601 string | Time the reading was recorded |
| site_id | string | Unique identifier for the farm/herd site |
| latitude | float | GPS latitude of the animal/sensor |
| longitude | float | GPS longitude of the animal/sensor |
| accel_mag_g | float | Accelerometer magnitude (g) — measures movement activity |
| ambient_temperature_c | float | Ambient temperature in °C at time of reading |
| status | string | Current reading status |
| alert_low_activity | boolean | true if movement is below expected daytime threshold — possible illness or injury |
| alert_geofence | boolean | true if animal GPS position is outside permitted farm boundary |
| alert_flee | boolean | true if sudden high-acceleration event detected — panic or predator threat |
 
Schema diagram: docs/diagrams/schema-v1.png — see [Database Diagram]
 
Validation rules (enforced by P3's ValidationService.kt):
• Null or missing values → rejected with a descriptive error message
• Values outside valid range → rejected
• Duplicate readings (same site_id + timestamp) → rejected
• Unknown site_id → 404 response
 
---
 
## [Personas]
 
> Owners: P1 (Persona 1 — Tom), P5 (Persona 2 — Priya) | Created: Week 1
 
---
 
### Persona 1 — Tom Hargreaves, 58 · Arable & Livestock Farmer
Location: Rural Yorkshire | Herd: ~200 beef cattle
 
Tom has farmed his whole life and is sceptical of new technology. He owns a smartphone but uses it mainly for calls and weather checks. He has no time to sit at a computer — he needs information instantly while out in the field.
 
Core needs: A single clear signal (safe / borderline / dangerous), no jargon, mobile-first, heat stress warnings in summer, waterlogged field alerts in winter.
 
Frustrations: Overly technical interfaces, information that requires interpretation, desktop-only tools.
 
How the system serves Tom: P1's live dashboard (index.html) is designed for Tom — colour-coded NORMAL / WARNING / CRITICAL indicators, readable on a 375px mobile screen, with no raw sensor values exposed unless requested.
 
---
 
### Persona 2 — Priya Nair, 29 · Agricultural Field Officer
Organisation: Regional farming advisory body | Scope: 15 farms
 
Priya is comfortable with technology and uses data tools regularly. She monitors conditions remotely between farm visits, needs to flag farms at risk (e.g. persistently high soil moisture indicating liver fluke risk), and produces written reports. Currently she collates data manually via emails and spreadsheets.
 
Core needs: Multi-site overview, historical trends with date/location filters, cross-farm comparison, CSV export for reports.
 
Frustrations: No multi-site overview, no date/location filtering, chasing farmers for readings, no export functionality.
 
How the system serves Priya: P2's historical trends view (trends.html) and P5's reporting portal (portal.html) are built around Priya's workflow — site filters, date range filters, cross-herd summaries, and CSV export.
 
---
 
### Persona 3 — Sipho Nkosi, 45 · Farm Security & Community Watch Manager
Location: East side of Cape | Scope: Large agricultural estate + community watch
 
Sipho coordinates security responses via his smartphone. He deals with livestock theft and trespassing and needs instant, reliable alerts when gates open at abnormal hours or perimeter fences are breached. He regularly works night shifts.
 
Core needs: Immediate push alerts for gate and fence breach events, real-time GPS tracking on flee events (accelerometer peak) to intercept rustlers, high-contrast mobile interface with critical alerts visible without navigating multiple screens, minimal false alarms.
 
Frustrations: False alarms, delayed notifications, inaccurate GPS on flee events, complex interfaces slowing response time.
 
How the system serves Sipho: P4's alerts panel (alerts.html) surfaces flee events, geofence breaches, and gate alerts immediately with high-contrast severity styling. P4 is responsible for ensuring accurate real-time GPS coordinates on flee events.
 
---
 
### Persona 4 — Dr. Sarah van de Merwe, 38 · Mobile Large Animal Veterinarian
Context: Multi-farm practice; works primarily from a tablet between visits
 
Dr. van de Merwe is analytical and data-driven in her approach to preventative medicine. Her primary focus is identifying sick or injured animals early — particularly through low-activity flags (accel_mag_g below threshold during daytime hours), which correlate with underlying illness.
 
Core needs: 7-day activity and ambient temperature history per herd (accessible before on-site visits), a dashboard view filtered to health metrics only with security/gate notifications excluded, low-activity flag surfaced prominently.
 
Frustrations: Only discovering illness after physical symptoms appear, dashboards that prioritise security over health metrics, no historical baseline data for comparison.
 
How the system serves Dr. van de Merwe: P4 must ensure alert_type filtering allows health-only views. P2's trends view supports 7-day lookbacks by herd. P1 must visually distinguish health alerts from security alerts on the dashboard.
 
---
 
## [Job Stories]
 
> Owners: P2 (charts/trends), P4 (alerts), P5 (portal) | Created: Week 1
 
Format: *"When I [situation], I want to [motivation], so I can [outcome]."*
 
Stubs must exist by end of Week 1. P2 writes minimum 2, P4 writes minimum 2, P5 writes minimum 2.
 
Example stories to guide format:
 
• P2 / Priya: When I need to review conditions across multiple farms this week, I want to filter the chart by site and date range, so I can identify which farms are showing concerning trends without visiting each one.

• P4 / Sipho: When a perimeter fence breach is detected at night, I want to receive an immediate alert with GPS coordinates, so I can dispatch my team to intercept the intruder quickly.

• P4 / Dr. van de Merwe: When I'm driving to a farm, I want to filter the alerts panel to health events only, so I can review low-activity flags without wading through security notifications.

• P5 / Priya: When I need to submit my monthly advisory report, I want to export filtered cross-site data as a CSV, so I can include it in my organisation's records without manually copying values.
 
---
 
## [User Stories & Backlog]
 
> Owner: All | Created: Week 2
 
Format: *"As a [persona], I want to [action], so that [benefit]."* Each story includes a story point estimate and MoSCoW priority.
 
Ownership by feature area:
• Dashboard stories → P1 writes, Week 2
• Chart/trends stories → P2 writes, Week 2
• Alert stories → P4 writes, Week 2
• Portal stories → P5 writes, Week 2
• All stories reviewed and prioritised together at the Week 2 team meeting
 
The full backlog lives on the GitHub Project Board — every story is a card, assigned to an owner, with status tracked across sprints.
 
---
 
## [Acceptance Criteria]
 
> Owner: P5 leads | Created: Week 1
 
Acceptance criteria are written for every portal feature and map directly to tests. Each criterion follows the format: *"Given [context], when [action], then [expected result]."*
 
Portal features requiring acceptance criteria (P5):
• Date range filter — correctly includes/excludes readings at boundaries
• Site filter — filters results to the selected site only
• Combined filter — date range and site applied simultaneously
• Cross-site summaries — min/max/avg per site calculated correctly
• CSV export — correct headers, correct values, empty result returns headers-only file (not an error)
 
Other team members are encouraged to add acceptance criteria for their own features and link them to tests.
 
---
 
## [Alert Rules]
 
> Owner: P4 (Alert System) | Created: Week 1
 
P4 defines and documents all threshold rules here. At minimum 3 rules must be defined, each with WARNING and CRITICAL thresholds. Rules are implemented in AlertEngine.kt.
 
| Alert Type | Field | WARNING | CRITICAL | Plain-language explanation | Primary persona |
|------------|-------|---------|----------|---------------------------|-----------------|
| Low Activity | accel_mag_g | Below expected daytime baseline | Sustained — no movement for extended period | "This animal has shown very little movement. It may be injured or unwell." | Dr. Sarah van de Merwe |
| Geofence Breach | latitude / longitude | Animal approaching boundary | Animal outside permitted boundary | "An animal has left the permitted grazing area." | Sipho Nkosi |
| Flee Event | accel_mag_g (spike) | Sudden high acceleration | Extreme acceleration — flee pattern | "A sudden panic movement has been detected. Possible predator or security threat." | Sipho Nkosi |
 
Exact numeric threshold values to be documented by P4 in Week 1 and updated as the system is implemented.
 
---
 
---
 
# 🎨 Design
 
---
 
## [Wireframes]
 
> Owner: P1 (index page) | Contributors: P2, P4, P5 | Created: Week 1
 
> ⚠️ Never delete old wireframe versions. Always save updates as v2, v3, etc. The rubric explicitly rewards evidence of incremental design change with justification.
 
| Wireframe | Owner | File location | Versions |
|-----------|-------|--------------|---------|
| Dashboard — live readings + status indicator | P1 | docs/wireframes/dashboard-vN.png | v1 (Week 1), v2 (Week 2), v3 (Week 3 if UX test led to changes) |
| Historical Trends + site list | P2 | docs/wireframes/trends-vN.png | v1 (Week 1), v2+ as needed |
| Active Alerts Panel | P4 | docs/wireframes/alerts-vN.png | v1 (Week 1), v2+ as needed |
| Reporting Portal | P5 | docs/wireframes/portal-vN.png | v1 (Week 1), v2 (Week 2), v3 (Week 3) |
 
Annotation requirements (all wireframes):
• Colour choices and contrast rationale
• Keyboard navigation notes
• Font sizing decisions
• Severity indicator placement (alerts panel — P4)
• Interaction rationale (portal — P5)
 
When a wireframe is updated, add a note to this page explaining what changed and why, and link both the old and new versions.
 
---
 
## [Storage Justification]
 
> Owner: P3 (Data Management & Validation) | Created: Week 1
 
P3 evaluates at minimum 2 storage options and documents the chosen approach here.
 
Options to evaluate: SQLite, flat JSON files, H2 in-memory, PostgreSQL.
 
Chosen approach: H2 in-memory (development) / PostgreSQL (production), via Exposed ORM.
 
The justification must explain:
• Why the chosen approach supports historical trend queries (needed by P2)
• Why it supports cross-site queries (needed by P5)
• Why it supports alert log persistence across restarts (needed by P4)
• Trade-offs acknowledged (e.g. H2 data lost on restart in dev)
 
---
 
## [Tech Decisions]
 
> Owners: P2 (charting library), P3 (backend framework) | Created: Week 1, updated Week 2+
 
### Charting Library — P2
 
P2 evaluates Chart.js, D3, and Recharts during the Week 1 spike and documents the decision here.
 
The justification must cover:
• What was evaluated and how (spike results — see [Spike Results]
• Why the chosen library was selected
• Known trade-offs (e.g. performance with large datasets, accessibility support)
• Any changes made after Week 2 implementation
 
Chosen library: Chart.js (CDN)
 
### Backend Framework — P3
 
P3 documents the rationale for Kotlin + Ktor + Gradle here, including alternatives considered.
 
This page is updated by P2 and P3 any time a significant technology decision is made or revised during the project.
 
---
 
## [API Reference]
 
> Owner: P3 | Contributors: P5 (portal data contracts) | Created: Week 2
 
All endpoints are documented here by P3 with full request/response examples and error codes. P5 adds a section in Week 2 documenting the exact fields and queries the portal consumes.
 
### Endpoints
 
#### GET /readings
Returns livestock readings for a herd within a date range.
 
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| site | string | Yes | Site/herd identifier |
| from | ISO 8601 | No | Start of date range |
| to | ISO 8601 | No | End of date range |
 
Consumed by: P1 (dashboard), P2 (charts), P5 (portal)
 
Example response:
json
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
 
 
Error codes: 404 unknown site | 400 malformed query params
 
---
 
#### GET /alerts
Returns alerts filtered by herd, severity, and/or alert type.
 
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| site | string | No | Filter by site/herd |
| severity | string | No | NORMAL, WARNING, or CRITICAL |
| type | string | No | low_activity, geofence, or flee |
 
Consumed by: P1 (dashboard alert panel), P4 (alerts page)
 
Empty result: Returns [] — never an error.
 
---
 
#### GET /sites
Returns all registered herds and farm sites.
 
Owner: P3 | Consumed by: P2 (site list), P5 (site filter dropdown)
 
---
 
#### GET /*
Static frontend assets served directly by Ktor.
 
Pages: index.html (P1), trends.html (P2), alerts.html (P4), portal.html (P5)
 
---
 
## [Database Diagram]
 
> Owner: P3 | Created: Week 1
 
The ERD documents all tables, fields, types, and relationships.
 
| Version | File | Notes |
|---------|------|-------|
| v1 | docs/diagrams/schema-v1.png | Initial schema — P3, Week 1 |
| v2 | docs/diagrams/schema-v2.png | Updated after implementation — P3, Week 2 |
 
> ⚠️ Never delete old versions. When updating, P3 adds a note here explaining what changed between versions.
 
---
 
## [Architecture & Class Diagram]
 
> Owner: P3 maintains | All update as needed | Created: Week 2
 
| Version | File | Notes |
|---------|------|-------|
| v1 | docs/diagrams/classes-v1.png | Initial backend classes — P3, Week 2 |
 
P4 adds alert model classes (AlertRule, AlertEvent, AlertSeverity) in Week 2, coordinating with P3 to keep a single diagram current.
 
Key classes:
 
| Class | Owner | Location |
|-------|-------|----------|
| LivestockReading | P3 | models/ |
| Herd | P3 | models/ |
| AlertRule | P4 | models/ |
| AlertEvent | P4 | models/ |
| AlertSeverity | P4 | models/ |
| AlertEngine | P4 | services/ |
| ValidationService | P3 | services/ |
| DatabaseConfig | P3 | database/ |
 
---
 
## [Alert Design]
 
> Owner: P4 (Alert System) | Created: Week 1, updated Weeks 2–3
 
This page documents how alerts are presented to users — visual design, plain-language copy, and severity distinction.
 
### Severity Levels
 
| Severity | Visual Treatment | Meaning |
|----------|-----------------|---------|
| NORMAL | Green indicator | Reading within safe bounds — no action required |
| WARNING | Amber indicator | Condition approaching a critical threshold — monitor closely |
| CRITICAL | Red indicator — prominent | Critical condition detected — immediate action required |
 
### Alert Panel Design Principles
 
• Plain-language explanations only — no raw sensor values or technical field names exposed to users
• Each alert displays: severity badge, alert type label, plain-language explanation, timestamp, and site/herd name
• No active alerts state: shows "No active alerts" — never blank or broken
• For Sipho Nkosi (Persona 3): High-contrast colours, large tap targets, critical alerts visible without scrolling — optimised for night use on mobile
• For Dr. van de Merwe (Persona 4): Alert type filter available — security/gate alerts can be hidden to show health alerts only
 
P4 must update this page whenever alert design changes during implementation.
 
---
 
## [Security Notes]
 
> Owner: P3 | Created: Week 3
 
P3 documents all security considerations for the data layer here after finalising the API in Week 3.
 
Required coverage:
• Input validation — all fields validated server-side; client input is never trusted
• Oversized inputs — 10,000-character site ID strings rejected gracefully (explicitly tested)
• Out-of-range values — negative readings and extreme floats rejected
• No raw exceptions exposed in API error responses — descriptive messages only
• Malformed timestamps — handled without crash
 
Security tests are detailed in [Test Setup]
 
---
 
---
 
# 🧪 Testing
 
---
 
## [Test Setup]
 
> Owner: P3 | Created: Week 1
 
### Running Tests
 
bash
cd backend
./gradlew test
 
 
### Running Linters
 
bash
./gradlew detekt
./gradlew ktlintCheck
 
 
### CI/CD
 
GitHub Actions (.github/workflows/ci.yml) — set up by P3 in Week 1 — runs ./gradlew test + Detekt on every push to every branch.
 
### Testing Philosophy
 
• TDD where possible. The person who writes the code should not be the person who writes its tests.
• Unit tests cover every function with logic and all boundary conditions.
• Integration tests cover every API endpoint end-to-end.
• Security inputs (malformed, oversized, out-of-range) are tested explicitly by P3.
 
### Testing Standards
 
| Type | Scope | Owner |
|------|-------|-------|
| Unit tests | Every function with logic; all boundary conditions | Not the code author |
| Integration tests | Every API endpoint end-to-end | P3 (API), P4 (alert flow), P5 (portal) |
| UX / manual tests | Documented with date, tester, tasks, findings, and changes made | P1 (dashboard), P5 (portal) |
| Accessibility tests | axe/WAVE every sprint — zero Level A WCAG errors in final system | P1 |
| Security tests | Malformed, oversized, out-of-range inputs tested explicitly | P3 |
 
---
 
## [Accessibility Log]
 
> Owner: P1 | Created: Week 1 — updated every sprint
 
P1 runs axe DevTools or WAVE on the dashboard every sprint and logs results here. Zero Level A WCAG errors are required before any merge to main.
 
Target standard: WCAG 2.1 Level AA
 
| Sprint | Date | Tester | Pages tested | Tool | Level A issues found | Level A issues resolved | Notes |
|--------|------|--------|-------------|------|---------------------|------------------------|-------|
| Week 1 | — | P1 | index.html (placeholder) | axe / WAVE | TBC | TBC | Initial scaffold check |
| Week 2 | — | P1 | index.html (shell) | axe / WAVE | TBC | TBC | Post-implementation |
| Week 3 | — | P1 | index.html (integrated) | axe / WAVE | TBC | TBC | Pre-merge gate |
 
Accessibility implementation requirements (P1):
• Skip link present
• ARIA roles on all interactive components
• Keyboard navigation: correct Tab order, visible focus ring, all elements reachable
• Colour contrast checked — status colours (NORMAL / WARNING / CRITICAL) must meet AA contrast ratios
 
---
 
## [UX Tests]

> Owners: P1 (dashboard), P2 (chart mobile check), P5 (portal) | Tests run: Week 3
 
Each UX test record must include: tester profile, task list, observations, issues found, and what changed as a result.
 
---
 
### UX Test 1 — Dashboard (P1, Week 3)
 
Test with at least 1 person outside the group.
 
Sample task list:
• "Find the current temperature for Herd A"
• "Identify whether there is an active warning right now"
• "Navigate to the historical trends page using only your keyboard"
 
| Field | Detail |
|-------|--------|
| Tester | TBC |
| Date | Week 3 |
| Issues found | TBC |
| Changes made | TBC |
| Wireframe updated? | TBC — if yes, save as dashboard-v3.png and note changes in Wiki |
 
---
 
### UX Test 1 — Portal (P5, Week 3)
 
Test with at least 1 person.
 
| Field | Detail |
|-------|--------|
| Tester | TBC |
| Date | Week 3 |
| Sample task | "Export readings for Site B for the last 7 days as a CSV" |
| Issues found | TBC |
| Changes made | TBC |
| Wireframe updated? | TBC — if yes, save as portal-v3.png and note changes in Wiki |
 
---
 
### Mobile Chart Check (P2, Week 3)
 
Manual check: chart is readable at 375px viewport width.
 
| Field | Detail |
|-------|--------|
| Tester | P2 |
| Date | Week 3 |
| Device / viewport | 375px (Chrome DevTools or physical device) |
| Pass / Fail | TBC |
| Issues / changes | TBC |
 
---
 
## [Spike Results]
 
> Owner: P2 | Created: Week 1
 
P2 builds a spike in Week 1 — one dummy time-series chart rendered in the browser with hardcoded data — to evaluate charting libraries. Results are documented here and feed into the decision logged in [Tech Decisions]
 
Libraries evaluated: Chart.js, D3, Recharts
 
| Library | Renders correctly? | Performance with large datasets | Accessibility support | Ease of integration | Selected? |
|---------|-------------------|---------------------------------|-----------------------|--------------------|----|
| Chart.js | TBC | TBC | TBC | TBC | TBC |
| D3 | TBC | TBC | TBC | TBC | TBC |
| Recharts | TBC | TBC | TBC | TBC | TBC |
 
Outcome and rationale to be documented by P2 after running the spike.
 
---
 
---
 
# 🤝 Meetings
 
---
 
## [Week 1]
 
> Minute-taker: Rotating | Actions assigned with owners
 
Agenda items:
• COIL workshop debrief — agree environmental focus, stakeholders, scope
• Confirm team roles (P1–P5)
• Assign scaffold tasks: frontend (P1), backend + CI (P3)
• Agree mock JSON data shape — P3 to share by end of week (unblocks P1, P2, P5)
• Assign all Week 1 documentation tasks
• Create all Wiki stubs
 
Required outputs this week:
 
| Output | Owner |
|--------|-------|
| Frontend scaffold on setup/frontend | P1 |
| Backend scaffold + Detekt/KtLint on setup/backend | P3 |
| CI workflow (.github/workflows/ci.yml) | P3 |
| Wireframe v1 (dashboard) | P1 |
| Wireframe v1 (trends) | P2 |
| Wireframe v1 (alerts) | P4 |
| Wireframe v1 (portal) | P5 |
| Schema diagram v1 | P3 |
| All Wiki stubs created | All |
| Mock JSON response shape shared | P3 |
 
---
 
## [Week 2]
 
> Minute-taker: Rotating | Actions assigned with owners
 
Agenda items:
• COIL wrap-up — confirm all COIL deliverables submitted
• Review GitHub Project Board — all user stories as cards with estimates
• Confirm backlog is prioritised (MoSCoW)
• Check P3 storage layer is ready — unblocks P1, P2, P5
• Confirm data contracts between P3 / P4 / P5 (portal queries)
• Review wireframe v2 updates
• Any blockers?
 
Required outputs this week:
 
| Output | Owner |
|--------|-------|
| Dashboard shell (responsive, ARIA roles) | P1 |
| Time-series chart component wired to mock data | P2 |
| Storage layer + GET /readings endpoint | P3 |
| Alert engine + GET /alerts endpoint | P4 |
| Portal date range + site filter UI | P5 |
| API Reference page in Wiki | P3 |
| Class diagram v1 | P3 (+ P4 adds alert classes) |
 
---
 
## [Week 3]
 
> Minute-taker: Rotating | Actions assigned with owners
 
Agenda items:
• Integration status — confirm P1 dashboard wired to P3 + P4 APIs
• Confirm P5 portal only consumes P3's API (no duplicated logic)
• UX test debrief — P1 and P5 share findings
• Accessibility log review — any Level A issues outstanding?
• Security tests complete (P3)?
• Retrospective 1 scheduling — P4 to lead
• Any blockers before submission?
 
Required outputs this week:
 
| Output | Owner |
|--------|-------|
| Dashboard integrated with live API data | P1 |
| Chart integrated with real historical data | P2 |
| Edge cases + security hardening complete | P3 |
| Alert panel wired + plain-language copy confirmed | P4 |
| CSV export + cross-site summaries implemented | P5 |
| UX Test 1 logged in Wiki | P1, P5 |
| Accessibility log updated (Week 3 run) | P1 |
| Retrospective 1 held and documented | P4 leads, all attend |
 
---
 
## [Retrospective 1]
 
> Owner: P4 leads and writes up | Held: End of Week 3 | All team attend
 
### Format
 
| Section | Content |
|---------|---------|
| What went well | _(to be filled after retro)_ |
| What didn't go well | _(to be filled after retro)_ |
| Action items | _(each must have a named owner and a deadline)_ |
 
### Action Items
 
| Action | Owner | Deadline |
|--------|-------|----------|
| _(item)_ | _(P1–P5)_ | _(date)_ |
 
All team members must agree on action items before the retro closes. Minutes written by P4.
 
---
 
## [Retrospective 2]
 
> Owner: All | Held: End of Week 5
 
### Format
 
| Section | Content |
|---------|---------|
| What went well | _(to be filled after retro)_ |
| What didn't go well | _(to be filled after retro)_ |
| Action items | _(each must have a named owner and a deadline)_ |
 
---
 
---
 
## ✅ Definition of Done
 
A task is only complete when all of the following are true:
 
1. Code is on a feature branch — never committed directly to main
2. KDoc comments on all public functions
3. Detekt + KtLint pass with zero significant issues
4. Tests written and passing
5. PR opened, reviewed, and approved by at least one teammate
6. CI passes on the PR
7. Merged to main
 
---
 
## ⚠️ Key Risks
 
| Risk | Mitigation | Owner |
|------|-----------|-------|
| P3 API not ready — blocks P1, P2, P5 | P3 provides agreed mock JSON responses by end of Week 1 | P3 |
| P5 duplicating P3's data logic | P5 must reuse P3's API only — enforced in PR review | All (PR reviewers) |
| Tests written only at the end | Tests listed as tasks per week — non-optional | All |
| WCAG failures found late | P1 runs axe/WAVE every sprint and logs results | P1 |
| Documentation left to the last week | Wiki stubs created in Week 1 — filled progressively | All |
| Old wireframes deleted | Versioned filenames — never delete, only add new versions | All |
| Main branch broken | Branch protection + required CI pass before any merge to main | P3 (setup), all |
 
---