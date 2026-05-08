# UX External Test - Dashboard Page

| Field | Detail |
|---|---|
| **Tool used** | Free-use UX Testing (external tester) |
| **Page tested** | Dashboard (`/`) - version 1 |
| **Tested by** | Anonymous |
| **Date** | 07/05/2026 |
| **Duration** | About 3 minutes |

### Procedure

The tester was given free, unguided use of the Dashboard page for a short session with no prior instructions or prompts. No tasks were set at the start. The point of the test was to see what stood out naturally, what confused them straight away, and whether the page felt clear enough to use without someone standing over them explaining it.

### Tester Feedback

> "The dashboard itself looked clean enough and I could tell what the page was trying to show me."

### Issues Identified

> "The recent critical alerts bit looked empty, so it made me think nothing serious had happened. If that section is meant to show the important alerts, it should not just look blank."

### Webpage at Time of Test

<!-- Paste the screenshot of the dashboard page here as it looked during the test -->
<img width="1709" height="982" alt="Screenshot 2026-05-08 at 11 59 02 am" src="https://github.com/user-attachments/assets/d4f18dd2-7683-4416-be32-e03ff1382121" />

### Actions Taken

| Issue | Action |
|---|---|
| Recent critical alerts dropdown was empty and did not show the expected critical alerts | Wired the dashboard to surface the recent critical alerts properly so the section no longer looks blank when critical data exists |

### Webpage After Changes

<!-- Paste the screenshot of the dashboard page after changes here -->
<img width="1708" height="983" alt="Screenshot 2026-05-08 at 12 03 54 pm" src="https://github.com/user-attachments/assets/5410b782-a95d-44d1-83cd-33bc013d2555" />


### Reflection

This test was meant to catch the sort of things that are easy to miss when you already know how the page works. What matters here is not just whether the dashboard technically works, but whether someone opening it for the first time understands what they are looking at, what matters most, and where they would go next if something looked wrong.

This one was useful because the issue was not subtle. An empty critical alerts section gives the wrong impression immediately, and that is the kind of thing that damages trust in the page fast. Once that was fixed, the dashboard made more sense as a page that is supposed to surface urgent information rather than hide it.
