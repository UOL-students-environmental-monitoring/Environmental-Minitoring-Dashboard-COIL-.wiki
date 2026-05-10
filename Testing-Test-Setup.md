# Testing/Test-Setup

This page explains how to run the tests for the livestock monitoring backend.
If you've just cloned the repo and want to check everything is working, this is your starting point.

---

# Testing/Test-Setup

This page explains how to run the tests for the livestock monitoring backend.
If you've just cloned the repo and want to check everything is working, this is your starting point.

---

## Prerequisites

Before running anything, make sure you have the following installed:

- **JDK 21** - the project is set to Java 21 (`jvmToolchain(21)` in `build.gradle.kts`)
- **Gradle** - no global install needed, the repo includes a Gradle wrapper (`gradlew`)
- A terminal / command prompt

You don't need to set up a database separately. The tests use an **H2 in-memory database**
that spins up automatically when the test suite starts and is thrown away when it finishes.

---

## Running the Tests

From the root of the `ktor-sample/` directory, run:

```bash
./gradlew test
```

On Windows:

```bash
gradlew.bat test
```

That's it. Gradle will compile the project, boot a test instance of the Ktor server,
run all the tests, and print a summary. The whole suite typically completes in under 30 seconds.

---

## What is tested?

`src/test/kotlin/ApplicationTest.kt` - the test file thrives in this location and covers three sectors:

## Unit tests - AlertEngine

These test the alert threshold logic, without manipulating the database or the server.
They check that the correct severity is returned for a given sensor reading.

| Scenario | Expected Result |
|---|---|
| Temperature above 35°C | `critical` |
| Temperature between 30–35°C | `warning` |
| `accel_mag_g` below 0.3 | `critical` (low activity) |
| `accel_mag_g` above 4.0 | `critical` (flee) |
| High temperature + low activity combined | `heat_collapse` alert added |

## Integration tests -API Endpoints

These spin up an actual Ktor test-server and fire HTTP requests and dummy data at it,
checking that the full stack behaves correctly end to end.

**POST `/api/ingest`**
- Valid payload -> `201 Created` with `"saved"` in the response
- Critical temperature payload -> derived status is `"critical"`
- Warning temperature payload -> derived status is `"warning"`
- Missing fields -> `400 Bad Request`
- Latitude/longitude out of physical range -> `400 Bad Request`
- Temperature out of physical range -> `400 Bad Request`
- Unknown `siteId` -> `400 Bad Request` with `"Unknown siteId"` message
- Malformed JSON -> `400 Bad Request`

**GET `/api/alerts`**
- Returns `200` with a JSON array
- After ingesting a critical reading, alert appears in the response
- Filtering by `site=herd_goat_B` returns empty array when only `herd_cattle_A` has alerts
- Filtering by `severity=critical` only returns critical alerts

**GET `/api/readings`**
- Missing `site` parameter -> `400 Bad Request`
- Unknown site -> `404 Not Found`
- Valid site -> `200` with a JSON array
- `from` / `to` date filters return only readings inside the range
- Combined site + date filter respects both conditions simultaneously

---

## How does this cover every test separately?

Every test starts with a clean slate. A `@BeforeTest` function runs before each individual test
and clears both `LivestockReadings` and `AlertsLog` so tests can't interfere with each other.
The `Sites` table is intentionally left intact because the two herds
(`herd_cattle_A`, `herd_goat_B`) are seeded once at startup and all tests depend on them existing.

## Ktlint and Detekt for static and styles testing

The project uses **Detekt** (static analysis) and **KtLint** (style enforcement).
These run automatically on every push via GitHub Actions, but can be ran locally using these cmd scripts:

```bash
./gradlew detekt
./gradlew ktlintCheck
```

Every push to every branch automatically triggers the CI pipeline (`.github/workflows/ci.yml`),
which runs `./gradlew test` and Detekt. You can see the results in the **Actions** tab on GitHub.
A PR cannot be merged unless CI is green.

Both must pass with zero significant issues before any PR can be merged.

---

## Troubleshooting

**Tests fail on first run with a database error**
This is usually fine, the `@BeforeTest` cleanup runs before the database has been initialised
on the very first test. The try-catch handles this gracefully and subsequent tests will pass normally.

**`./gradlew` permission denied on Mac/Linux**
Run `chmod +x gradlew` once to make the wrapper executable, then retry.

**Port already in use**
The test server uses a random port internally, so this shouldn't happen during tests.
If you see it during `./gradlew run`, make sure nothing else is running on port 8080.






