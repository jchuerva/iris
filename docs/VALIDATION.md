# Iris validation plan

## Current status

No checks have been run in this repository. Every item below is `NOT RUN`.
The plan records the evidence needed before Iris may be treated as production
safe; it is not a claim that any behavior works.

## Required evidence

| Check | Required evidence | Status |
|---|---|---|
| Native catalog baseline | Record application and catalog versions, schema, integrity result, and a restorable isolated baseline. | NOT RUN |
| Property persistence | Write Iris-prefixed properties, restart, rescan, and verify no manual metadata or catalog data was lost. | NOT RUN |
| Property lifecycle | Test rename, move, copy, delete/reimport, and temporary media unavailability; record ID changes and recovery behavior. | NOT RUN |
| Concurrent writes | Exercise representative simultaneous catalog use and Iris writes; no corruption, lost updates, or unbounded locks. | NOT RUN |
| Payload limits | Measure supported property sizes at 10 KB, 100 KB, 1 MB, and 10 MB, including latency and failure behavior. | NOT RUN |
| Recipe roundtrip | Capture a real native recipe and resources, store, restore, reopen, and render it; compare recipe bytes and output. | NOT RUN |
| Native versioning | Compare catalog state before and after an external edit and test supported history or relation records in isolation. | NOT RUN |
| Source pairing | Verify RAW+JPEG and Live Photo cases without grouping by filename alone; confirm the edit remains attached to the actual source. | NOT RUN |
| Publication | Atomically replace a preferred derived JPEG; verify output, catalog visibility, identity, relations, and unchanged originals. | NOT RUN |
| Recovery | Restore a consistent catalog backup and recover recipes after an ID change; verify required resources and archival renders. | NOT RUN |
| Integrity | Confirm the native schema is unchanged, integrity checks pass, original hashes are unchanged, and no unintended permanent sidecars remain. | NOT RUN |

## Test environment

Use isolated copies of the catalog and representative media. Record the exact
operating system, architecture, editor version, catalog application version,
database path, and library root. Never point integration tests at production
catalogs or originals.

Before a destructive test:

1. close the catalog application when taking a file-level baseline;
2. hash source fixtures;
3. record catalog schema and integrity results;
4. take a consistent backup;
5. preserve a separate copy for each test.

Private images, database copies, recipe contents, credentials, and personal
metadata stay out of version control. Each run should document commands,
expected results, observed results, relevant logs, and retained evidence.

## Production gates

- Unsafe catalog writes or routine property loss block production adoption.
- Recipe loss during normal lifecycle operations blocks database-only editing.
- Failure to recover after deletion or reimport blocks the affected workflow.
- Unsupported native history may use the grouping fallback, but the reduced
  behavior and manual recovery requirements must be documented.
- A failed restore or missing required resource blocks any claim that a recipe
  is recoverable.
- Synthetic benchmarks do not prove performance at production catalog size.

Use only `PASS`, `FAIL`, `BLOCKED`, or `NOT RUN` status values. Report the actual
version, command, and evidence for every result; successful compilation alone is
not validation.
