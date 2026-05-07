# Storage Justification

The storage choice has to support more than "it works on my machine". It needs to handle historical queries, cross-site reporting, and alert persistence in a way that still makes sense when the project grows beyond the first demo.

## Options Considered

- SQLite
- Flat JSON files
- H2 in-memory
- PostgreSQL

## Chosen Approach

Use H2 in-memory for development and PostgreSQL for production, with Exposed ORM.

## Why This Choice Makes Sense

### H2 in development

- Fast to spin up
- Good for local testing and quick iteration
- No extra service setup just to start coding

### PostgreSQL in production

- Better fit for real persistence
- Handles cross-site queries more credibly
- Stronger long-term option once data volume and reporting needs grow

### Exposed ORM

- Keeps the Kotlin data and database layer closer together
- Gives the backend a cleaner path from schema to query logic

## Trade-Offs

- H2 is convenient but data disappears on restart, so it is not enough on its own for anything beyond dev use.
- JSON files are simple but become awkward fast once filtering, aggregation, and validation matter.
- SQLite is lightweight, but the H2 plus PostgreSQL split gives a clearer dev-to-prod path for this stack.

## Requirement Fit

| Need | Why the chosen stack supports it |
| --- | --- |
| Historical trend queries | Relational storage is a better fit than flat files |
| Cross-site reporting | SQL querying handles grouped and filtered reporting more naturally |
| Alert history persistence | PostgreSQL gives a sensible home for durable alert records |

This is the kind of choice that should stay boring and dependable. That is a good thing.
