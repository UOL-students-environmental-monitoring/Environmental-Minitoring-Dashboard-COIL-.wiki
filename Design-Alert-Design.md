# Alert Design

Alerts are only useful if a person can understand them quickly under pressure. This page covers
presentation, wording, and filtering — not the threshold logic itself, which lives in
[`Requirements/Alert-Rules`](../Requirements/Alert-Rules).

The decisions here are driven by two main personas: Sipho, who needs the fastest possible
response to security events, and Dr. Sarah, who needs to separate health signals from security
noise. Every design decision on this page traces back to one of those two needs.

---

## Severity Levels

| Severity | Visual treatment | Meaning | Persona driver |
|---|---|---|---|
| `NORMAL` | Green filled circle + "Normal" label | Reading is within safe bounds — no action needed | Tom (at-a-glance reassurance) |
| `WARNING` | Amber filled circle + "Warning" label | A condition is approaching risk and should be monitored | Tom, Dr. Sarah |
| `CRITICAL` | Red filled circle + bold "Critical" label + left border accent | A serious condition has been detected — action is required now | Sipho, Tom |

### Why colour is not used alone

WCAG 1.4.1 (Use of Colour) requires that colour is not the only visual means of conveying
information. For that reason, every severity level combines colour with an icon and a text
label. This also supports Sipho's night-use case — a dim screen in the dark still needs to
communicate severity clearly.

The implementation in `alerts.html` uses `.alert-card.critical`, `.alert-card.warning`, and
`.alert-card.normal` CSS classes. Each class applies both a colour variable (`--danger`,
`--amber`, `--accent`) and a distinct left border weight, so severity is distinguishable even
in greyscale or high-contrast mode.

---

## Alert Card Structure

Every alert card rendered in the UI must include the following fields. This structure was
agreed between P1 and P4 during Week 2 integration planning.

| Field | Source | Example |
|---|---|---|
| Severity label | `AlertSeverity` enum | `CRITICAL` |
| Alert type | `alert_geofence`, `alert_flee`, `alert_low_activity` field | `Geofence Breach` |
| Site / herd name | `site_id` | `Site A — North Paddock` |
| Timestamp | `timestamp` | `14:32 · 08 May 2026` |
| Plain-language explanation | Pre-written copy per alert type (see below) | `An animal has left the permitted boundary...` |

### Empty state

When there are no active alerts, the panel must display a clear message — "No active alerts"
— rather than being left blank. A blank panel is ambiguous: it could mean there are no alerts,
or it could mean the data failed to load. This is tested in the P4 integration tests.

---

## Alert Panel Principles

These principles were established during wireframe design and have not changed between
versions. Any future change to them must be noted in [`Design/Wireframes`](../Design/Wireframes)
with a justification.

- **Plain language, not field names.** Users never see `alert_geofence = 1` or raw
  `accel_mag_g` values in alert copy. The explanation tells them what is happening and what
  they might need to do.
- **Severity is always explicit.** Both visually (colour + icon + label) and in the card
  content (severity word used in the explanation text).
- **Critical information is not hidden.** On mobile, CRITICAL alerts are at the top of the
  list and visible without scrolling. No detail is locked behind a second tap on the primary
  alerts page.
- **Timestamp and site are always present.** Sipho needs to know when and where. An alert
  without location is not actionable.
- **Never blank.** Empty states are always handled explicitly — see above.

---

## Plain-Language Copy

The copy below is the canonical wording for each alert type. It was written with Tom and
Sipho as the primary audience — plain, direct, and focused on what the user should do rather
than only what happened. Dr. Sarah's filtering need is handled separately (see below).

### `alert_geofence` — Geofence Breach

| Severity | Copy |
|---|---|
| `WARNING` | An animal at **{site}** appears to be near the boundary of the permitted area. Check GPS coordinates and confirm whether action is needed. |
| `CRITICAL` | An animal at **{site}** has left the permitted boundary. GPS coordinates: **{lat}, {lon}**. Investigate immediately. |

**Rationale:** The CRITICAL version includes coordinates directly in the card. Sipho should
not have to click through to a detail view to find out where to go.

### `alert_flee` — Flee / Panic Event

| Severity | Copy |
|---|---|
| `CRITICAL` | A sudden movement spike has been detected at **{site}**. This may indicate a predator threat or disturbance. Check the area immediately. GPS: **{lat}, {lon}**. |

**Rationale:** Flee events are always CRITICAL — there is no WARNING tier for a panic event.
The copy is written to communicate urgency without alarming the reader unnecessarily. It tells
Sipho what the system detected and what it might mean, without pretending the system knows more
than it does.

### `alert_low_activity` — Low Activity

| Severity | Copy |
|---|---|
| `WARNING` | An animal at **{site}** has shown below-normal movement for an extended period. This may indicate illness or injury. Review activity trends for this herd. |
| `CRITICAL` | An animal at **{site}** has shown very little movement for a prolonged period during daytime hours. Veterinary assessment is recommended. |

**Rationale:** The copy links directly to Dr. Sarah's workflow — it uses the word
"veterinary" deliberately and points her toward the trends view for context. Raw
`accel_mag_g` values are not shown in the copy; if she needs them, they are available in
the trend chart.

---

## Persona-Specific Design Requirements

### Sipho Nkosi — Security response

Sipho is the primary user of the alerts page during high-urgency events. His requirements
drive the following design decisions:

- CRITICAL alerts are sorted to the top of the list on page load — sort order is
  `CRITICAL → WARNING → NORMAL`, then by timestamp descending within each group
- Left border accent on CRITICAL cards is 4px wide — visually distinct even on a small screen
  at low brightness
- Alert type label (`GEOFENCE BREACH`, `FLEE EVENT`) is displayed in uppercase bold at the
  top of the card — the most important word is the first thing read
- GPS coordinates are included inline on CRITICAL geofence and flee cards — no second tap
  required
- The alerts page is the only page in the system where no filters are applied by default —
  everything is visible on arrival

See [`Testing/Accessibility-Log`](../Testing/Accessibility-Log) for contrast ratio results on
the CRITICAL card design.

### Dr. Sarah van de Merwe — Health monitoring

Dr. Sarah's main frustration is security events getting in the way of health signals. Her
requirements drive the following:

- An alert type filter is available on the alerts page: `All` / `Low Activity` / `Geofence`
  / `Flee` — independently selectable
- The filter state persists within a session so she does not have to reapply it each time she
  navigates back to the page
- Low-activity alert copy explicitly references the trends view, giving her a direct path from
  the alert to the 7-day context she needs
- The filter defaults to `All` — Sipho's use case is not degraded by Dr. Sarah's filtering
  requirement

---

## Accessibility Requirements

These requirements apply to the alert panel and were checked using axe DevTools each sprint.
Results are logged in [`Testing/Accessibility-Log`](../Testing/Accessibility-Log).

| Requirement | WCAG criterion | Implementation |
|---|---|---|
| Severity not conveyed by colour alone | 1.4.1 Use of Colour | Icon + text label + border weight used alongside colour |
| Contrast ratio ≥ 4.5:1 for all text | 1.4.3 Contrast (Minimum) | Verified with axe — `--danger` on `--surface` passes at 5.2:1 |
| Alert panel reachable by keyboard | 2.1.1 Keyboard | Tab order confirmed: filter → alert cards → dismiss buttons |
| Alert cards have ARIA roles | 4.1.2 Name, Role, Value | Cards use `role="alert"` for CRITICAL items; `role="status"` for others |
| Focus ring visible on all interactive elements | 2.4.7 Focus Visible | CSS `outline` set globally; not suppressed |

---

## Design Version History

| Version | File | Change | Reason | Sprint |
|---|---|---|---|---|
| v1 | `docs/wireframes/alerts-v1.png` | Initial design — single list, no filter, colour-only severity | First draft | Week 1 |
| v2 | `docs/wireframes/alerts-v2.png` | Added text label + icon to severity; added empty state message | axe audit found 1.4.1 failure on v1; empty state was ambiguous in UX test 1 | Week 3 |
| v3 | `docs/wireframes/alerts-v3.png` | Added alert type filter for Dr. Sarah; CRITICAL sort-to-top behaviour added | Dr. Sarah persona review in Week 4 identified security noise problem | Week 4 |

> Old versions are never deleted. See [`Design/Wireframes`](../Design/Wireframes) for all
> versions with annotations.

---

## Related Pages

- [`Requirements/Alert-Rules`](../Requirements/Alert-Rules) — threshold values and severity mapping
- [`Requirements/Personas`](../Requirements/Personas) — Sipho and Dr. Sarah full profiles
- [`Requirements/Job-Stories`](../Requirements/Job-Stories) — job stories driving alert design
- [`Design/Wireframes`](../Design/Wireframes) — annotated wireframe versions
- [`Testing/Accessibility-Log`](../Testing/Accessibility-Log) — axe/WAVE results per sprint
- [`Testing/UX-Tests`](../Testing/UX-Tests) — UX test records referencing alert panel feedback
