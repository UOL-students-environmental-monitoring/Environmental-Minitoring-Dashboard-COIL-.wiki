# Tech Decisions

This page is where we record why the stack choices were made, especially the ones that affect more than one person.

## Charting Library

### Chosen library

Chart.js via CDN

### Why it won

- Quick to integrate into a simple Ktor-served frontend
- Good enough for the trend views we need
- Lower setup cost than heavier alternatives

### Alternatives considered

- D3
- Recharts

### Trade-Offs

- D3 gives more control but costs more implementation time
- Recharts is comfortable in React, but this frontend is plain HTML, CSS, and JavaScript
- Chart.js is the most practical middle ground for this project

## Backend Framework

### Chosen stack

Kotlin, Ktor, and Gradle

### Why it fits

- Ktor keeps the backend fairly direct rather than hiding everything behind heavy framework magic
- Kotlin is a good fit for structured models, validation, and service code
- Gradle is already the natural build tool for the stack

## Rule For Future Decisions

If a major decision changes after implementation starts, the update needs to say:

- What changed
- Why it changed
- What trade-off we accepted

Otherwise the page turns into a list of conclusions with no reasoning, which is not useful to anyone.
