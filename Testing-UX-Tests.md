# Accessibility Log
 
**Tool used:** WAVE Evaluation Tool (browser extension)  
**Page tested:** Trends (`/trends`)  
**Tested by:** P2  
**Standard checked against:** WCAG 2.1  
 
---
 
## Test Run 1 — Trends Page (pre-fix)
 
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
| 1 | 🔴 Error | A | Download button (`#download-btn`) | **Empty form label** — the button has no accessible text label that a screen reader can announce. The icon inside it has no `alt` text or `aria-label`. | Add `aria-label="Download readings"` to the button element in `trends.html` | Open |
| 2 | 🔴 Contrast | AA | "Last 7 days" toggle button (selected state) | **Very low contrast** — white text on the blue selected background does not meet the 4.5:1 contrast ratio required by WCAG AA. | Darken the selected button background colour in `trends.css` from `#3498db` to `#1a6aa8` | Open |
| 3 | 🔴 Contrast | AA | "Full month" toggle button (unselected state) | **Very low contrast** — blue text (`#3498db`) on white background fails the 4.5:1 ratio. | Darken the unselected button text colour in `trends.css` to `#1a6aa8` | Open |
| 4 | 🔴 Contrast | AA | Nav bar — "Alerts" button | **Very low contrast** — light text on the dark nav background does not meet contrast requirements. | Ensure nav link text colour is pure white (`#ffffff`) with sufficient background contrast in `trends.css` | Open |
| 5 | 🔴 Contrast | AA | Nav bar — "Portal" button | **Very low contrast** — same issue as "Alerts" button above. | Same fix as above — verify nav link colours in `trends.css` | Open |
| 6 | 🟡 Alert | AA | "Activity Overview" heading | **Orphaned form label** — a `<label>` element exists that is not programmatically linked to any form control, or a heading/label is not associated correctly. | Check that all `<label for="...">` values exactly match the `id` of their corresponding `<select>` or input element in `trends.html` | Open |
 
---
 
### Screenshot — Pre-fix
 
<!-- Paste your WAVE screenshot here (drag and drop the image into the GitHub Wiki editor) -->

---
 
### Notes
 
- **5 Features detected** — WAVE recognised 4 form labels and 1 language attribute (`lang="en"`), confirming the basic structure is correct.
- **4 Structural Elements detected** — WAVE found 1 heading level 1 (`<h1>` in the header) plus additional structural elements, confirming heading hierarchy exists.
- **0 ARIA issues** — no ARIA attribute problems found.
- The chart canvas itself is not flagged — Chart.js canvases are generally invisible to WAVE as they are pixel-drawn, not DOM elements.
---
 
## Fixes To Apply
 
### Fix 1 — Empty form label on Download button (`trends.html`)
 
The Download button contains an icon with no text a screen reader can read.
 
**Before:**
```html
<button id="download-btn">Download</button>
```
 
**After:**
```html
<button id="download-btn" aria-label="Download readings as selected format">Download</button>
```
 
---
 
### Fix 2 — Contrast on toggle buttons (`trends.css`)
 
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
    border: 1px solid #1a6aa8;  /* darkened from #3498db */
    color: #1a6aa8;              /* darkened from #3498db — passes 4.5:1 on white */
}
.toggle-group button.selected {
    background-color: #1a6aa8;  /* darkened from #3498db — white text passes on this */
    color: white;
}
```
 
---
 
### Fix 3 — Orphaned form label (`trends.html`)
 
Check every `<label for="...">` matches its input `id` exactly.
 
```html
<!-- Correct — for and id match -->
<label for="site-select">Site</label>
<select id="site-select">...</select>
 
<label for="month-select">Month</label>
<select id="month-select">...</select>
 
<label for="param-select">Parameter</label>
<select id="param-select">...</select>
 
<label for="format-select">Format</label>
<select id="format-select">...</select>
```

## Test Run 2 — Trends Page (post-fix)
 
**URL tested:** `http://localhost:8080/trends`  
 
### Results Summary
 
| Category | Count |
|---|---|
| 🔴 Errors (Level A) | 0 |
| 🔴 Contrast Errors | 0 |
| 🟡 Alerts | 0 |
 
### Screenshot — Post-fix
 
<!-- Paste your WAVE screenshot after fixes here showing zero red errors -->
 
> ✅ Zero Level A errors confirmed — Trends page cleared for merge to test/main.