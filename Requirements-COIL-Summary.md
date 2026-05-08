# COIL Summary & Scope

## Project Overview

This project is a full-stack environmental monitoring system for **livestock farm management**, created as part of the COMP2850 COIL programme in collaboration with partner universities.

The system turns raw sensor readings into **actionable information** for people who are busy, often outside, and responsible for several herds at once. The goal is not to show data for the sake of it. The goal is to surface the right signal at the right time, in a form the user can understand without having to decode technical detail first.

---

## Agreed Environmental Focus

During the COIL workshops, the team agreed on **livestock welfare monitoring** as the environmental focus. This was chosen over alternatives such as flood risk and air quality because:

- The dataset provided (GPS, accelerometer, ambient temperature) maps directly and meaningfully onto livestock welfare scenarios
- The stakeholder group spans both field-level and analytical users, creating a richer and more realistic design challenge
- Livestock welfare decisions are time-critical and consequence-heavy, which makes alert design and UX quality matter in ways that are directly assessable

The four priority conditions the system monitors are:

| Condition | Why it matters |
|---|---|
| **Heat stress** | Prolonged high ambient temperature causes illness and death in livestock — early warning is critical |
| **Low activity** | Sustained inactivity during daytime hours is a reliable early indicator of injury or illness |
| **Geofence breach** | Animals leaving a permitted boundary may indicate a fence failure, predator presence, or theft |
| **Flee / panic event** | Sudden high-acceleration movement suggests a predator threat or active rustling — requires the fastest possible response |

---

## Stakeholders

The following stakeholders were identified during the COIL workshops. Each has been developed into a full persona (see [`Requirements/Personas`](../Requirements/Personas)).

| Stakeholder | Role | Core need | Persona link |
|---|---|---|---|
| **Tom Hargreaves**, 58 | Arable & Livestock Farmer, Yorkshire | At-a-glance safe/borderline/dangerous signal on mobile, in the field, with no jargon | [Persona 1](../Requirements/Personas#tom-hargreaves) |
| **Priya Nair**, 29 | Agricultural Field Officer | Multi-site visibility, date and location filters, CSV export for reporting and compliance | [Persona 2](../Requirements/Personas#priya-nair) |
| **Sipho Nkosi**, 34 | Farm Security Officer (night shift) | Immediate, high-contrast flee and geofence breach alerts — simple enough to act on in the dark | [Persona 3](../Requirements/Personas#sipho-nkosi) |
| **Dr. Sarah van de Merwe**, 38 | Mobile Large Animal Veterinarian | Health-focused trend data (low activity, temperature over time) filterable away from security events | [Persona 4](../Requirements/Personas#dr-sarah-van-de-merwe) |

These personas shaped the scope decisions and directly informed the design of every major system component. See [`Requirements/Job-Stories`](../Requirements/Job-Stories) for the job stories derived from each persona.

---

## Scope Decisions

### What is in scope

| Feature | Justification |
|---|---|
| Live dashboard with severity-coded status indicators | Tom needs a quick signal on mobile without having to dig for it — this is the primary use case |
| Historical trend charts filterable by site and time | Priya and Dr. Sarah both need to look at patterns over time across multiple herds |
| Active alerts panel with plain-language explanations | All personas need alerts they can act on without having to interpret raw values |
| Geofence breach and flee event detection | This is Sipho's main need — fast, unambiguous breach and panic alerts |
| Low-activity detection | This is Dr. Sarah's main need — an early signal of illness before physical symptoms appear |
| Reporting portal with cross-site summaries and CSV export | Priya's reporting and compliance workflow depends on this |
| Mobile-first, WCAG 2.1 AA accessible design | Tom uses the system in the field on mobile, and Sipho uses it at night — both need a high-contrast, easy-to-navigate interface |

### What is out of scope (and why)

| Feature | Reason excluded |
|---|---|
| Real-time sensor hardware integration | No physical hardware — system uses a realistic synthetic dataset |
| Push/SMS notifications | Outside the scope of a web-based prototype at this stage |
| Multi-language support | Identified as a potential extension; deprioritised to protect core delivery quality |
| User authentication and role-based access | Not required by the brief for a prototype; security considerations documented in [`Design/Security-Notes`](../Design/Security-Notes) |

---

## System Scope by Role

| Role | Responsibility |
|---|---|
| **P1** | Live dashboard, status indicators, mobile-first layout, accessibility |
| **P2** | Historical trends, charting, site and time filtering, charting library selection |
| **P3** | Sensor data fields, validation rules, storage layer, API contracts |
| **P4** | Threshold rules, alert logic, severity behaviour, alert UX and plain-language explanations |
| **P5** | Reporting portal, cross-site summaries, date/location filters, CSV export |

---

## Tech Stack

| Layer | Technology | Justification |
|---|---|---|
| Backend | Kotlin + Ktor + Gradle | Strongly typed, JVM-based, well-suited to REST API development |
| Frontend | HTML, CSS, JavaScript served by Ktor | No framework overhead; keeps the stack simple and within the team's comfort zone |
| Charts | Chart.js via CDN | Evaluated against D3 and Recharts during the Week 1 spike — chosen because it integrates easily with vanilla JS and still gives enough features for time-series data (see [`Testing/Spike-Results`](../Testing/Spike-Results)) |
| Database | H2 (development), PostgreSQL (production) via Exposed ORM | H2 supports fast local iteration; PostgreSQL provides production durability. Storage approach justified in [`Design/Storage-Justification`](../Design/Storage-Justification) |
| Linting | Detekt + KtLint | Enforces Kotlin coding conventions automatically in CI |
| CI/CD | GitHub Actions | Runs lint and tests on every PR — no merge to `main` without passing CI |
| Testing | JUnit | Standard JVM testing framework; supports both unit and integration tests |
| Accessibility target | WCAG 2.1 AA | Checked every sprint using axe DevTools — log at [`Testing/Accessibility-Log`](../Testing/Accessibility-Log) |

---

## Definition of Success

By the end of the project, the system should demonstrate:

- A live dashboard that is readable on mobile and useful at a glance, with no technical jargon shown to the user
- Trend charts that can be filtered by site and time period, serving both the farmer and the field officer persona
- Alerts that are plain-language, severity-aware, and directly linked to the threshold rules defined in [`Requirements/Alert-Rules`](../Requirements/Alert-Rules)
- A reporting portal that supports cross-site summaries and CSV export for Priya's compliance workflow
- Documentation that traces every significant design decision back to a persona, job story, or test finding, so another person can understand how the system fits together without guessing

---

## Related Pages

- [`Requirements/Personas`](../Requirements/Personas)
- [`Requirements/Job-Stories`](../Requirements/Job-Stories)
- [`Requirements/User-Stories`](../Requirements/User-Stories)
- [`Requirements/Alert-Rules`](../Requirements/Alert-Rules)
- [`Design/Wireframes`](../Design/Wireframes)
- [`Design/Tech-Decisions`](../Design/Tech-Decisions)
- [`Testing/Accessibility-Log`](../Testing/Accessibility-Log)
