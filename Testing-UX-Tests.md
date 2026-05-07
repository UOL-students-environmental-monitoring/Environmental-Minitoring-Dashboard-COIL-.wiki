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








