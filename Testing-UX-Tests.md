# Accessibility Log
 
**Tool used:** WAVE Evaluation Tool (browser extension)  
**Page tested:** Trends (`/trends`) version 1 
**Tested by:** P2
**Date tested:** 06/05/2026
**Standard checked against:** WCAG 2.1  
 
---
 
## Test Run 1 - Trends Page (pre-fix)
 
**URL tested:** `http://localhost:8080/trends`  
**Server state:** Running locally with seeded database  
**AIM Score:** 6.7 out of 10  
 
---
 
### Results Summary
 
| Category | Count |
|---|---|
| 🔴 Errors (Level A) | 1 |
| 🔴 Contrast Errors | 4 |
| 🟡 Alerts | 1 |
| 🟢 Features | 5 |
| 🔷 Structural Elements | 4 |
| 🟣 ARIA | 0 |
 
> **Target:** Zero 🔴 Level A errors before merging to test/main.
 
---
 
### Detailed Findings
 
| # | Icon | WCAG Level | Element / Location | Issue Description | Fix Applied | Status |
|---|---|---|---|---|---|---|
| 1 | 🔴 Error | A | Download button (`#download-btn`) | **Empty form label** - the button has no accessible text label that a screen reader can announce. The icon inside it has no `alt` text or `aria-label`. | Add `aria-label="Download readings"` to the button element in `trends.html` | Open |
| 2 | 🔴 Contrast | AA | "Last 7 days" toggle button (selected state) | **Very low contrast** - white text on the blue selected background does not meet the 4.5:1 contrast ratio required by WCAG AA. | Selected toggle: #3498db → #1a6aa8 (~5.1:1 ratio, passes AA) | Open |
| 3 | 🔴 Contrast | AA | "Full month" toggle button (unselected state) | **Very low contrast** - blue text (`#3498db`) on white background fails the 4.5:1 ratio. | Unselected toggle text/border: #3498db → #1a6aa8 (same ratio) | Open |
| 4 | 🔴 Contrast | AA | Nav bar - "Alerts" button | **Very low contrast** - light text on the dark nav background does not meet contrast requirements. |  Nav links: color: white → color: #ffffff WAVE can fail to resolve the white keyword when the parent uses a transparent background, so an explicit hex is more reliable | Open |
| 5 | 🔴 Contrast | AA | Nav bar - "Portal" button | **Very low contrast** - same issue as "Alerts" button above. | Nav links: color: white → color: #ffffff WAVE can fail to resolve the white keyword when the parent uses a transparent background, so an explicit hex is more reliable | Open |
| 6 | 🟡 Alert | AA | "Activity Overview" heading | **Orphaned form label** - a `<label>` element exists that is not programmatically linked to any form control, or a heading/label is not associated correctly. | Replaced the orphaned <label>&nbsp</label> with <span aria-hidden="true"> - a <label> with no for attribute is invisible to screen readers but still flagged by WAVE; the <span> serves the same visual alignment purpose without the error | Open |
 
---
 
### Screenshot - Pre-fix
 
<!-- Paste your WAVE screenshot here (drag and drop the image into the GitHub Wiki editor) -->
<img width="1905" height="946" alt="Screenshot 2026-05-07 093105" src="https://github.com/user-attachments/assets/0525550c-de74-4be2-aec6-de8529f11450" />


---
 
### Notes
 
- **5 Features detected** — WAVE recognised 4 form labels and 1 language attribute (`lang="en"`), confirming the basic structure is correct.
- **4 Structural Elements detected** — WAVE found 1 heading level 1 (`<h1>` in the header) plus additional structural elements, confirming heading hierarchy exists.
- **0 ARIA issues** — no ARIA attribute problems found.
- The chart canvas itself is not flagged — Chart.js canvases are generally invisible to WAVE as they are pixel-drawn, not DOM elements.
---
 
## Fixes To Apply
 
### Fix 1 - Empty form label on Download button (`trends.html`)
 
The Download button contains an icon with no text a screen reader can read.
 
**Before:**
```html
<button id="download-btn">Download</button>
```
 
**After:**
```html
<span class="control-label-spacer" aria-hidden="true"></span>
<button id="download-btn" class="download-btn" aria-label="Download readings as selected format">Download</button>
```
 
---
 
### Fix 2 - Contrast on toggle buttons (`trends.css`)
 
The selected (blue) and unselected toggle button colours both fail the WCAG AA 4.5:1 contrast ratio.
 
**Before:**
```css
.toggle-group button {
    border: 1px solid #3498db;
    color: #3498db;
}
.toggle-group button.selected {
    background-color: #3498db;
    color: white;
}
```
 
**After:**
```css
.toggle-group button {
    padding: 8px 18px;
    /* #1a6aa8 instead of the original #3498db, the lighter blue only gave ~2.9:1 contrast
       against white, which fails WCAG AA (needs 4.5:1). #1a6aa8 gives ~5.1:1. */
    border: 1px solid #1a6aa8;
    background-color: white;
    color: #1a6aa8;
    font-size: 0.9rem;
    cursor: pointer;
    margin-right: -1px; /* overlaps the shared border between buttons */
}
.toggle-group button.selected {
    /* same #1a6aa8 fix white text on the darker blue gives ~5.1:1 contrast ratio */
    background-color: #1a6aa8;
    border-color: #1a6aa8;
    color: #ffffff;
}
```
 
---
 
### Fix 3 - White Keyword Resolution (`trends.css`)
 
Light text on the Dark nav background does not meet contrast requirements.
 
```css
nav a {
    text-decoration: none;
    /* explicit hex instead of the keyword "white", WAVE cannot always resolve
       the keyword when the parent background is transparent, causing false contrast failures */
    color: #ffffff;
    padding: 7px 18px;
    border-radius: 4px;
    font-size: 0.9rem;
    background-color: transparent;
    border: 1px solid rgba(255, 255, 255, 0.3);
    transition: background-color 0.2s;
}
```

## Test Run 2 - Trends Page (post-fix)
 
**URL tested:** `http://localhost:8080/trends`  
 
### Results Summary
 
| Category | Count |
|---|---|
| 🔴 Errors (Level A) | 0 |
| 🔴 Contrast Errors | 0 |
| 🟡 Alerts | 1 |
 
### Screenshot - Post-fix
 
<!-- Paste your WAVE screenshot after fixes here showing zero red errors -->
<img width="1904" height="943" alt="image" src="https://github.com/user-attachments/assets/0c959564-ae5d-4fad-86b9-476196cfd81e" />

 
> ✅ Zero Level A errors confirmed - Trends page cleared for merge to test/main.

---

## UX External Test — Trends Page (v1)

| Field | Detail |
|---|---|
| **Tool used** | Free-use UX Testing (external tester) |
| **Page tested** | Trends (`/trends`) — version 1 |
| **Tested by** | Anonymous |
| **Date** | 06/05/2026 |
| **Duration** | 5 minutes |

### Procedure

The tester was given free, unguided use of the Trends page for 5 minutes with no prior instructions or prompts. No tasks were set — the goal was to observe natural interaction behaviour and collect unprompted feedback.

### Tester Feedback

> "Everything was functional, that was good. I can see the buttons clearly and the selecting of dropdown menus is easy to use."

### Issues Identified

> "UI is not appealing enough to me, it seems very cheap and looks like you didn't put any effort."
> "UI shows a portal button in the navigation bar, but when I click on it, nothing happens."

### Webpage at Time of Test

<img width="1919" height="824" alt="Screenshot 2026-05-07 155213" src="https://github.com/user-attachments/assets/44c7516f-f6c4-4317-9a31-befb91b98732" />

### Actions Taken

| Issue | Action |
|---|---|
| UI perceived as low-effort / unappealing | Researched modern user interfaces that abide by WAVE rules and implemented it in trends.css |
| Redundant Portal button | Removed <a href="/static/portal.html">Portal</a> |

### Webpage after Time of Test

<img width="1919" height="799" alt="Screenshot 2026-05-07 162207" src="https://github.com/user-attachments/assets/0be72477-4d1d-4011-b426-ff20cb60bc22" />


### Reflection

This test revealed redundancies in UI that are very easy to miss and that the client always comes first. If the UI is not attracting customers, then its useability is pointless. In further iterations I will be ensuring the CSS aspect of the webpage abides by WAVE rules and is constantly checked by an external.

# Alerts Page - Tests
**Tool used:** WAVE Evaluation Tool (browser extension)  
**Page tested:** Alerts (`/alerts`) version 1
**Tested by:** P1
**Date tested** 07/05/2026
**Standard tested against:** WCAG 2.1

---

## Test Run 1 - Alerts Page, pre-fix

**URL Tested:** 'http://localhost:8080/alerts'
**Server state:** Running locally with seeded database

---
## Results Summary
### 3 issues detected - all to do with contrast requirements
### "Elements must meet minimum colour contrast requirements"
* This means that alerts page has 3 elements that do not contrast enough against background colour
* This makes it difficult for people with visual impairments, directly affecting Tom (an older farmer)
* This will also affect Sipho as he will be reading this information as night

## Specific errors found from findings
1. Contrast error, --text-secondary, WCAG Level AA, the secondary text of the alerts page is not distinguished enough from it's background
2. Contrast error, --text-muted, WCAG Level AA, the muted grey text was too light to stand out of the background

###  These 2 contrast errors created the 3 issues.
### The text secondary issue meant that:
* The Alerts Page did not meet the WCAG AA Standard of a 4.5:1 ratio from text to background

### The text-muted issue meant that the muted grey used for:
* timestamps and siteID's was not dark enough for users to see clearly

## Screenshot Pre-fix

<img width="1080" height="615" alt="B31EED8A-46F1-4E7A-AE82-45CCA4794CC8" src="https://github.com/user-attachments/assets/f5a39d84-8025-4fa0-bb5c-b8fdc5e68ac1" />

## Fixes To Apply

### Fix 1 - Change text-secondary so that meets requirements to stand out from background
Colour changed to a darker colour

**Before:**
```html
--text-secondary #6b6860;
```

**After:**
```html
--text-secondary: #4a4845;
```

### Fix 2 - Change text-muted to a darker colour
This will allow Timestamps and siteID's to be more visible meeting WCAG requirements

**Before:**
```html
--text-muted #9e9b94;
```

**After:**
```html
--text-muted: #6b6860;
```


## Test Run 2 - Alerts Page, After fix was implemented

**URL tested:** `http://localhost:8080/Alerts`  
 
### Results Summary
 
| Category | Count |
|---|---|
| 🔴 Errors (Level A) | 0 |
| 🔴 Contrast Errors | 0 |
| 🟡 Alerts | Last 30/ most recent 30 |

### Screenshot - Post-fix

<img width="1080" height="573" alt="2E9BCEF6-194D-46A2-AC2B-A45CD897DE9A" src="https://github.com/user-attachments/assets/ef65d063-7ff3-4f9a-b8aa-96054b57c937" />

> ✅ Zero Level A errors confirmed - ALerts page cleared for merge to test/main.

---

## UX External Test — Alerts Page (v1)

| Field | Detail |
|---|---|
| **Tool used** | Free-use UX Testing (external tester) |
| **Page tested** | Alerts (`/alerts`) — version 1 |
| **Tested by** | Anonymous |
| **Date** | 07/05/2026 |
| **Duration** | 5 minutes |

### Procedure

The tester was given free, unguided use of the Alerts page for 5 minutes with no prior
instructions or prompts. No tasks were set — the goal was to observe natural interaction 
behaviour and collect unprompted feedback.

### Tester Feedback

> "The page is functional and I can choose specific data between herds. The menus are very
easy to use"

### Issues Identified

> "The Alerts Page does not match the same style as the Dashboard and Trends Page which overall
is unorganised"

### Webpage at time of Test



### Actions taken
### Font-family and font-mono were changed to the same as the Dashboard and Trends page,
    this was done so they all match, pages now become organised as the user recommended

### Webpage after the time of test

<img width="1080" height="615" alt="C9BDE2A7-4B86-40F8-9E83-294CD15E8C8F" src="https://github.com/user-attachments/assets/d9ac22f7-3e67-49e3-a8e8-350fce8303d2" />


### Reflection

This test revealed problems between the pages in the app, for an app to merge and become as one to the user,
they must match in style, this can be a common mistake as say for example a small miscommunication between me and my
team mates, could cause the website to look unappealing. If the app does not look good to the users, it will
not attract people, so it's useability or effectiveness becomes useless. In further development, I will be
ensuring that the aspects of my page does not arise any issues when tested by WAVE and can be tested by an
external client.














