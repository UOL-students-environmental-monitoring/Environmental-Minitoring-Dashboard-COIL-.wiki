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