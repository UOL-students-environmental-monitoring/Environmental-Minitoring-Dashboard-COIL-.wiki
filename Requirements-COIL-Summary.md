# COIL Summary And Scope

This project is a full-stack environmental monitoring system for livestock farm management, built as part of the COMP2850 COIL programme.

The system tracks the things that matter most to livestock welfare and day-to-day farm response:

- GPS location
- Accelerometer-based movement activity
- Ambient temperature
- Severity-based alerts
- Historical trends and reporting

The core idea is not just "show the data". It is to turn raw readings into something people can actually act on when they are busy, outside, or responsible for several herds at once.

## Environmental Focus

The agreed focus is livestock welfare monitoring, especially:

- Heat stress
- Low activity that may suggest illness or injury
- Geofence breaches
- Flee or panic events

## Stakeholders

| Stakeholder | Why they matter |
| --- | --- |
| Tom Hargreaves | Needs a quick, field-ready sense of whether stock are safe or not |
| Priya Nair | Needs multi-site visibility and proper reporting support |
| Sipho Nkosi | Needs fast, reliable breach and flee alerts |
| Dr. Sarah van de Merwe | Needs health-focused trends and early warning signs |

## Scope By Role

| Role | Main contribution |
| --- | --- |
| P1 | Live dashboard, status indicators, mobile-first layout |
| P2 | Historical trends, charting, filtering, charting-library choice |
| P3 | Sensor fields, validation, storage, API contracts |
| P4 | Threshold rules, alert logic, severity behaviour, alert UX |
| P5 | Reporting portal, summaries, filters, CSV export |

## Tech Stack Snapshot

| Layer | Technology |
| --- | --- |
| Backend | Kotlin, Ktor, Gradle |
| Frontend | HTML, CSS, JavaScript served by Ktor |
| Charts | Chart.js via CDN |
| Database | H2 in development, PostgreSQL in production, Exposed ORM |
| Linting | Detekt and KtLint |
| CI/CD | GitHub Actions |
| Testing | JUnit |
| Accessibility target | WCAG 2.1 AA |

## What Success Looks Like

By the end of the project, the repo should give us:

- A live dashboard that is readable on mobile and useful at a glance
- Trends that can be filtered by site and time
- Alerts that are plain-language and severity-aware
- A reporting portal that supports cross-site summaries and CSV export
- Enough documentation that another person can understand how the system fits together without guessing
