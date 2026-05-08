# Environmental Monitoring Dashboard Wiki

This wiki is the working record for the COMP2850 COIL livestock welfare monitoring project. It sits alongside the main repository and keeps the requirements, design decisions, meeting notes, and delivery rules in one place so the project story is easy to follow.

Repo: [Environmental-Minitoring-Dashboard-COIL-](https://github.com/UOL-students-environmental-monitoring/Environmental-Minitoring-Dashboard-COIL-)

## What This Project Is

We are building a full-stack environmental monitoring system for livestock farm management. The system watches GPS location, movement activity, and ambient temperature across multiple herds and sites, then turns that into a live dashboard, alerts, trends, and reporting.

The practical point is simple: someone out in the field needs to spot trouble quickly, and someone managing several sites needs enough history and structure to act on it.

## Quick Navigation

### Requirements
- [COIL Summary & Scope](Requirements-COIL-Summary)
- [Data Model](Requirements-Data-Model)
- [Personas](Requirements-Personas)
- [Job Stories](Requirements-Job-Stories)
- [User Stories & Backlog](Requirements-User-Stories)
- [Acceptance Criteria](Requirements-Acceptance-Criteria)
- [Alert Rules](Requirements-Alert-Rules)

### Design
- [Wireframes](Design-Wireframes)
- [Storage Justification](Design-Storage-Justification)
- [Tech Decisions](Design-Tech-Decisions)
- [API Reference](Design-API-Reference)
- [Database Diagram](Design-Database)
- [Architecture & Class Diagram](Design-Architecture)
- [Alert Design](Design-Alert-Design)
- [Security Notes](Design-Security-Notes)

### Testing
- [Test Setup](Testing-Test-Setup)
- [Accessibility Log](Testing-Accessibility-Log)
- [UX Tests](Testing-UX-Tests)
- [UX Tests 2 - Dashboard](Testing-UX-Tests-2)
- [Spike Results](Testing-Spike-Results)

### Meetings
- [Week 1](Meetings-Week-1)
- [Week 2](Meetings-Week-2)
- [Week 3](Meetings-Week-3)
- [Retrospective 1](Meetings-Retrospective-1)
- [Retrospective 2](Meetings-Retrospective-2)

## Team Shape

| Person | Focus |
| --- | --- |
| P1 | Dashboard UI and layout |
| P2 | Charts and historical trends |
| P3 | Backend, validation, and storage |
| P4 | Alert system and alert presentation |
| P5 | Analysis, reporting, and CSV export |

## Definition Of Done

A task is only done when all of this is true:

1. The work is on a feature branch, not pushed straight to `main`.
2. Public Kotlin code is documented with KDoc.
3. Detekt and KtLint pass cleanly.
4. Tests exist and pass.
5. A pull request is opened and reviewed.
6. CI passes on that pull request.
7. The change is merged properly.

## Key Risks To Keep In View

| Risk | Why it matters | Mitigation | Owner |
| --- | --- | --- | --- |
| P3 API slips | It blocks P1, P2, and P5 almost immediately | Share the agreed mock JSON shape in Week 1 and keep contracts stable | P3 |
| P5 rebuilds backend logic in the frontend | That creates drift and duplicated bugs | Reuse P3 endpoints only and catch this in review | All reviewers |
| Testing gets left until the end | Then the last week turns into cleanup panic | Put tests into weekly outputs, not "later" work | All |
| Accessibility is checked too late | Fixes become expensive and rushed | Run WAVE or axe each sprint and log it | P1 |
| Documentation becomes an afterthought | People stop trusting the wiki | Keep pages updated as work lands | All |
