# Personas

These are the people the system is really for. If a feature looks clever but does not help one of these people make a better or faster decision, it is probably noise.

Every significant design decision in this project — layout, alert severity language, filter options, export format — should be traceable back to one of these personas. Links to the job stories and user stories derived from each persona are included at the bottom of each profile.

---

## Persona 1 — Tom Hargreaves

> **"I need to know if something is wrong before I finish my coffee, not after I've read three screens."**

| | |
|---|---|
| **Age** | 58 |
| **Role** | Arable and livestock farmer |
| **Location** | Rural Yorkshire |
| **Herd size** | ~200 beef cattle |
| **Primary device** | Mobile phone, outdoors |
| **Tech literacy** | Low — comfortable with calls and texts, not dashboards |
| **Accessibility needs** | Outdoor glare conditions; needs high contrast and large touch targets |

### Context of use

Tom is rarely at a desk. He checks the system while walking between fields, during feeding rounds, and occasionally in low light early in the morning. He needs to understand the state of the herd in under ten seconds. If the interface requires reading, scrolling, or interpreting raw numbers, he will not use it.

### What Tom needs

- A single, obvious signal showing whether things are safe, borderline, or dangerous — one look, one decision
- Mobile-first design that works in direct sunlight and with muddy hands
- Plain-language warnings that tell him what to do, not just what happened
- GPS location of any animal in distress so he can act immediately

### What frustrates Tom

- Interfaces full of technical jargon he has not asked to learn
- Information that requires interpretation before it is useful
- Anything that assumes he is sitting at a desk with time to explore

### What the system must do for Tom

The dashboard must surface the overall herd status immediately on load, without requiring Tom to navigate or configure anything. Raw sensor values should be available but secondary. Alert language must be in plain English — "Animal outside boundary — check the east field" rather than "alert_geofence = 1".

### Design implications

- Status indicators use colour and icon, not just text (WCAG contrast ratio ≥ 4.5:1)
- Font size minimum 16px on mobile
- Touch targets minimum 44×44px
- No information hidden behind tabs on the primary status view
- Dashboard tested at 375px viewport width

### Linked job stories

- [When I'm in the field and something goes wrong, I want to see the overall herd status immediately, so I can decide whether to drop what I'm doing](../Requirements/Job-Stories#js-tom-1)
- [When an alert is triggered, I want to see its location on a map, so I can go straight to where the problem is](../Requirements/Job-Stories#js-tom-2)

### Linked user stories

- [US-01: Dashboard status indicator](../Requirements/User-Stories#us-01)
- [US-02: Mobile-responsive layout](../Requirements/User-Stories#us-02)
- [US-08: Plain-language alert explanations](../Requirements/User-Stories#us-08)

---

## Persona 2 — Priya Nair

> **"I cover fifteen farms. I need the system to save me time, not create more admin."**

| | |
|---|---|
| **Age** | 29 |
| **Role** | Agricultural field officer |
| **Coverage** | ~15 farms |
| **Primary device** | Laptop, occasionally tablet |
| **Tech literacy** | High — comfortable with data, spreadsheets, and reporting tools |
| **Accessibility needs** | No specific needs identified |

### Context of use

Priya spends her days moving between farms and writing reports for agricultural bodies and insurers. She needs to be able to pull up trend data for any site quickly, compare across sites, and export data in a format she can use in external reports. She does not want to manually copy readings from a screen — that is work the system should save her from doing.

### What Priya needs

- A multi-site overview so she can triage which farms need attention without visiting each one
- Historical trend charts filterable by site, date range, and metric
- Cross-site comparison to identify outliers or seasonal patterns
- CSV export so she can include data in reports without rekeying it
- Date and location filters that work quickly and reliably

### What frustrates Priya

- Having to chase readings manually across multiple disconnected sources
- No shared overview that spans all farms at once
- Data that is visible on screen but not exportable in a usable format

### What the system must do for Priya

The trends view and reporting portal must support filtering by site and date range without page reloads. Cross-site summaries (min, max, average) must be available without Priya needing to calculate them manually. CSV export must include all filtered fields, not just a subset.

### Design implications

- Date range picker with clear labelling (from / to)
- Site filter supports selecting multiple sites simultaneously
- Export button is visible without scrolling on the portal page
- Exported CSV column headers match the field names in the data model

### Linked job stories

- [When I'm writing a monthly farm health report, I want to filter readings by date and site and export them, so I don't have to manually copy data from the screen](../Requirements/Job-Stories#js-priya-1)
- [When I'm checking in on multiple farms, I want a cross-site summary view, so I can identify which sites need attention without visiting each one individually](../Requirements/Job-Stories#js-priya-2)

### Linked user stories

- [US-03: Historical trend charts](../Requirements/User-Stories#us-03)
- [US-04: Site and date filter](../Requirements/User-Stories#us-04)
- [US-09: CSV export](../Requirements/User-Stories#us-09)
- [US-10: Cross-site summary](../Requirements/User-Stories#us-10)

---

## Persona 3 — Sipho Nkosi

> **"When a flee alert goes off at 2am, I need to know exactly where to go and what I'm dealing with. Not in three taps — now."**

| | |
|---|---|
| **Age** | 45 |
| **Role** | Farm security and community watch manager |
| **Shift pattern** | Includes regular night shifts |
| **Primary device** | Mobile phone |
| **Tech literacy** | Moderate — comfortable with apps, not with dashboards or data analysis |
| **Accessibility needs** | High-contrast interface essential for night use; minimal navigation depth |

### Context of use

Sipho is responsible for the physical security of the farm and surrounding community. He is often outdoors at night, operating under low-light conditions and needing to respond fast. When a geofence breach or flee event triggers, every second he spends navigating the interface is a second not spent responding. He needs the critical information — what happened, where — to be immediately visible without any configuration or exploration.

### What Sipho needs

- Immediate, unmistakable alerts for geofence breach and flee events
- Accurate GPS coordinates or a map view so he can intercept directly
- High-contrast visual design that is readable in the dark
- Critical information visible on the first screen, without menus or filters
- Reliability — false alarms waste response capacity and erode trust in the system

### What frustrates Sipho

- False alarms that send him to the wrong location
- Delayed or missed notifications when timing is critical
- Interfaces that require navigation when speed matters
- GPS data that is imprecise or missing

### What the system must do for Sipho

The alerts page must present CRITICAL severity events at the top, in a visually distinct style that does not require colour alone to communicate urgency (WCAG 1.4.1). Geofence and flee alerts must include the site name and, where possible, the GPS coordinates of the relevant animal. The interface must function in low-light conditions — dark mode or high-contrast mode is a design requirement, not a preference.

### Design implications

- CRITICAL alerts rendered with icon + colour + bold text (never colour alone)
- Alert card shows: severity, type, site name, timestamp, plain-language explanation
- No alert information hidden behind a detail view on the primary alerts page
- Interface tested for readability at screen brightness 30% (night use simulation)
- Minimum touch target size 44×44px for all interactive elements

### Linked job stories

- [When a flee event is detected at night, I want to see the alert and location immediately on my phone, so I can respond before the animals get far](../Requirements/Job-Stories#js-sipho-1)
- [When I'm on a night patrol, I want CRITICAL alerts to be visually unmistakable, so I don't miss them when I'm tired or distracted](../Requirements/Job-Stories#js-sipho-2)

### Linked user stories

- [US-05: Active alerts panel](../Requirements/User-Stories#us-05)
- [US-06: Geofence alert display](../Requirements/User-Stories#us-06)
- [US-07: Flee alert display](../Requirements/User-Stories#us-07)
- [US-08: Plain-language alert explanations](../Requirements/User-Stories#us-08)

---

## Persona 4 — Dr. Sarah van de Merwe

> **"By the time an animal looks sick, I've already missed the window. I need the system to show me the pattern before it becomes a crisis."**

| | |
|---|---|
| **Age** | 38 |
| **Role** | Mobile large animal veterinarian |
| **Coverage** | Multiple farms, Eastern Cape region |
| **Primary device** | Tablet (used in a vehicle between farm visits) |
| **Tech literacy** | High — analytically minded, comfortable with charts and clinical data |
| **Accessibility needs** | No specific needs identified; tablet use means medium viewport sizes must be supported |

### Context of use

Dr. Sarah is rarely at a desk. She works from her tablet while travelling between farms, reviewing data before an on-site visit so she can form a baseline before she arrives. She thinks in terms of patterns and baselines, not single events. A one-off low-activity reading might be noise; five consecutive low-activity readings during daytime hours is a clinical signal. She needs the system to help her see that difference without having to pull raw data and calculate it herself.

### What Dr. Sarah needs

- Seven-day lookbacks for activity (`accel_mag_g`) and temperature per site
- The ability to filter alerts and trends to health-relevant signals only, excluding security events (geofence, flee)
- Low-activity alerts clearly distinguished and easy to find
- Enough historical context to establish what is normal for a given herd before making a judgement

### What frustrates Dr. Sarah

- Finding out an animal is seriously ill only after obvious physical symptoms appear — by then early intervention is no longer possible
- Dashboards that surface security events above health signals, making her scroll past noise to find what she needs
- No historical baseline to compare current readings against

### What the system must do for Dr. Sarah

The trends view must support filtering by metric type (activity vs temperature), by site, and by date range of at least 7 days. The alerts view must support filtering by alert type, so Dr. Sarah can show only `alert_low_activity` events without `alert_geofence` and `alert_flee` events competing for her attention. Chart tooltips must show exact values so she can assess them clinically.

### Design implications

- Trends chart supports metric selection (accel_mag_g, ambient_temperature_c independently)
- Alert type filter on the alerts page (low activity / geofence / flee — selectable independently)
- Chart tooltips show value + timestamp on hover/tap
- 7-day and 30-day time range options explicitly available
- Tablet viewport (768px) tested and confirmed usable

### Linked job stories

- [When I'm driving to a farm, I want to review the last 7 days of activity and temperature for that herd, so I have a baseline before I arrive](../Requirements/Job-Stories#js-sarah-1)
- [When I'm reviewing alerts, I want to filter to low-activity events only, so I can focus on health signals without wading through security noise](../Requirements/Job-Stories#js-sarah-2)

### Linked user stories

- [US-03: Historical trend charts](../Requirements/User-Stories#us-03)
- [US-04: Site and date filter](../Requirements/User-Stories#us-04)
- [US-11: Alert type filter](../Requirements/User-Stories#us-11)

---

## Persona Coverage Summary

| System area | Tom | Priya | Sipho | Dr. Sarah |
|---|---|---|---|---|
| Dashboard status indicators | ✅ Primary | | | |
| Mobile-first layout | ✅ Primary | | ✅ | |
| Historical trend charts | | ✅ Primary | | ✅ Primary |
| Site and date filters | | ✅ Primary | | ✅ |
| Active alerts panel | ✅ | | ✅ Primary | |
| Geofence and flee alerts | ✅ | | ✅ Primary | |
| Low-activity alerts | | | | ✅ Primary |
| Alert type filter | | | | ✅ Primary |
| Plain-language explanations | ✅ Primary | | ✅ | |
| CSV export | | ✅ Primary | | |
| Cross-site summary | | ✅ Primary | | |
| High-contrast / night mode | | | ✅ Primary | |
| Tablet viewport support | | | | ✅ Primary |

---

## Related Pages

- [`Requirements/Job-Stories`](../Requirements/Job-Stories)
- [`Requirements/User-Stories`](../Requirements/User-Stories)
- [`Requirements/COIL-Summary`](../Requirements/COIL-Summary)
- [`Design/Wireframes`](../Design/Wireframes)
- [`Testing/UX-Tests`](../Testing/UX-Tests)
- [`Testing/Accessibility-Log`](../Testing/Accessibility-Log)

