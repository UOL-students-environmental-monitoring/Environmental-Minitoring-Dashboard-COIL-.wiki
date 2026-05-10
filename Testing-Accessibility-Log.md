# Testing/Static-Analysis-Log

This page documents the use of Detekt for static analysis, where we document,
what it found, what we decided to fix, what we chose to leave, and why.
Detekt runs automatically on every push via GitHub Actions, but we also ran it
manually during development to catch issues before they reached a PR.

---

## Run 1 - Initial Detekt Report

**Date:** 06/05/2026
**Who:** P3
**How:** `./gradlew detekt` - output viewed as HTML report in browser

### What the Report Showed

The first time we ran Detekt properly and actually read the output, it surfaced
61 findings across the codebase. The metrics breakdown was:

| Metric | Value |
|---|---|
| Lines of code | 1,247 |
| Source lines of code | 908 |
| Comment lines | 164 |
| Comment ratio | 18% |
| Cyclomatic complexity | 90 |
| Cognitive complexity | 121 |
| Total findings | 61 |

Honestly, 61 findings sounds alarming, but a lot of them were minor style issues
rather than anything that would actually break the system. We categorised them by
effort to plan and manage which problems we were going to tackle first:

| Priority | Issue | Count | Effort |
|---|---|---|---|
| Easy | Wildcard imports | 2 | Minutes |
| Easy | Line length violations | 2 | Minutes |
| Easy | Empty / swallowed catch blocks | 5 | Minutes |
| Medium | Magic numbers | 31 | 30–60 min |
| Medium | InvalidPackageDeclaration | 9 | Move files or suppress |
| Hard | LongMethod / Complexity | 3 | Refactoring |

The biggest single finding was `CyclomaticComplexMethod` on `configureRouting()`
in `Routing.kt`. It had a complexity score of 26, which was well above Detekt's threshold of 15.
This was due to `configureRouting()` performing a lot: registering every route,
handling static files, and containing validation logic all in one place.

### Fix 1 - AlertTrigger formatting in AlertEngine.kt

**Finding:** Cognitive complexity was being pushed up partly by the way `alerts.add(AlertTrigger(...))`
calls were written, where all arguments crammed onto one line, making the logic hard to follow at a glance.

**What we changed:** Reformatted each `alerts.add()` call so each parameters sits on its own line,
matching Kotlin's standard trailing-lambda style. This didn't change any behaviour,
it purely made the code easier to read and review.

Before:
```kotlin
alerts.add(AlertTrigger(parameter = "temperature", severity = "critical", message = "Ambient temperature above ${CRITICAL_TEMP_C}°C - critical heat stress"))
```

After:
```kotlin
alerts.add(
    AlertTrigger(
        parameter = "temperature",
        severity = "critical",
        message = "Ambient temperature above ${CRITICAL_TEMP_C}°C - critical heat stress"
    )
)
```

## Fix 2 - Magic Numbers Extracted to Named Constants

**Finding:** Detekt flagged 31 magic number violations across the codebase.
Magic numbers are raw numeric values written directly in code with no explanation
of what they mean for example, writing `0.3` in an if-statement gives the reader
no clue that this represents the critical low-activity threshold for an animal.

**What we changed:** All alert threshold values in `AlertEngine.kt` were extracted
into named private constants at the top of the object. This means the numbers
are only written once, and every reference to them uses a self-explanatory name instead.

```kotlin
private const val CRITICAL_TEMP_C = 35.0
private const val WARNING_TEMP_C  = 30.0
private const val CRITICAL_ACCEL_G = 0.3
private const val WARNING_ACCEL_G  = 0.6
private const val CRITICAL_FLEE_G  = 4.0
private const val WARNING_FLEE_G   = 3.0
```
<img width="865" height="543" alt="Screenshot 2026-05-10 233253" src="https://github.com/user-attachments/assets/befe40c1-794d-4251-9b15-0e6d73675674" />

Now, anywhere in the file that checks whether an animal's temperature is dangerously
high reads `data.ambientTemperatureC > CRITICAL_TEMP_C` rather than
`data.ambientTemperatureC > 35.0`.

**Why this matters beyond just satisfying Detekt:** If a threshold ever needs
changing lets say the vet states that 33°C should be the new warning level then
there is exactly one place to update it. Before this fix, the same number could
have appeared in multiple places and it would be easy to miss one, introducing
a subtle bug. Named constants make that kind of change safe and fast.

**Usages:** Each constant is used in multiple places across `AlertEngine.kt`,
as shown by the usage counts visible in the IDE (e.g. `CRITICAL_TEMP_C` has 2 usages,
`WARNING_TEMP_C` has 3 usages). Detekt confirmed zero magic number violations
in `AlertEngine.kt` after this fix was applied.

## Fix 3 - CyclomaticComplexMethod on configureRouting()

**Finding:** Detekt flagged `configureRouting()` in `Routing.kt` with a score of 26,
 well above the project threshold of 15. This happened because
`configureRouting()` was doing too much in one place as explained earlier above.

**Before: everything in one place:**
```kotlin
fun Application.configureRouting() {
    routing {
        staticResources("/static", "static")
        get("/") { ... }
        get("/api/readings") {
            // validation logic
            // database query
            // response
        }
        get("/api/alerts") {
            // validation logic
            // database query
            // response
        }
    }
}
```

**What was changed:** Each route was integrated into its own private function,
named simply after the endpoint it handles. `configureRouting()` now just
calls them in order, it no longer contains any logic itself.

**After: routes separated in focused functions:**
```kotlin
fun Application.configureRouting() {
    routing {
        staticResources("/static", "static")
        readingsRoute()
        alertsRoute()
        sitesRoute()
        dashboardCriticalAlertsRoute()
        ingestRoute()
    }
}

private fun Route.readingsRoute() {
    get("/api/readings") {
        // all readings logic lives here, and only here
    }
}

private fun Route.alertsRoute() {
    get("/api/alerts") {
        // all alerts logic lives here, and only here
    }
}
```

**Why this works:** Detekt measures the complexity of each function individually.
Splitting logic out, no single function accumulates enough branches and
conditions to breach the threshold score of 15. Overall complexity 
distributed across smaller, more focused functions.

**Why this is better code regardless of Detekt:** If something goes wrong with
the alerts endpoint, you know exactly which function to open. Before the refactor,
you'd be scrolling through a single enormous function trying to find the right section.
Each private function now has one clear responsibility, which also makes
peer-reviewing PRs significantly easier.

**Status:** This fix is present in the repository. `Routing.kt`
follows this structure, with `configureRouting()` acting solely as a registration
list and all route logic contained in their respective private functions.

# ktlint Testing

## Run 1 - Initial ktlint Report

**Date:** 06/05/2026
**Who:** P3
**How:** `./gradlew ktlintCheck`

## Majority of problems were fixed using:

`./gradlew ktlintFormat`
