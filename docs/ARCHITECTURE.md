# Iris architecture

## Purpose

Iris preserves editor-native recipes, manages multiple virtual versions of an
edit, renders them when supported, and publishes the preferred version. It is a
local service with an adapter boundary for external editors. Its implementation
language has not been selected.

This is a design target. There is no implementation yet, and none of the storage
or editor behavior has been validated.

## System boundary

```mermaid
flowchart LR
    C[API client] --> API[REST API]
    API --> V[Version manager]
    API --> R[Render service]

    E[External editor] <--> A[Editor adapter]
    A --> S[Recipe synchronizer]
    S --> M[Recipe manager]
    M <--> V
    V <--> DB[(Local catalog)]
    R <--> A
    R --> CACHE[(Render cache)]
    V --> P[Version publisher]
    R --> P
    P --> OUT[(Published output)]
    P --> N[Native version adapter]
    N --> DB
```

| Module | Iris responsibility |
|---|---|
| Editor adapter | Capture recipes, restore temporary editor files, report optional capabilities, and render or detect manual export. |
| Recipe synchronizer | Observe editor artifacts and transfer each recipe revision to the recipe manager. |
| Recipe manager | Preserve opaque native recipe bytes and their required editor, engine, source, and resource metadata. |
| Version manager | Own virtual versions, revisions, preferred selection, and catalog references. |
| Render service | Produce a derived image through a capable adapter or a manual-export workflow. |
| Version publisher | Publish a stable derived image and register native relations where validated. |
| Native version adapter | Translate validated Iris version metadata into supported native catalog operations. |
| REST API | Expose Iris capabilities without exposing database files or arbitrary paths. |

The editor remains an external dependency. A user edits directly in that
editor; Iris observes, preserves, restores, and publishes the result.

## Editor adapter contract

An adapter reports each capability explicitly. Missing or unknown support must
not be inferred.

| Capability | Contract |
|---|---|
| Capture | Return the exact native recipe produced by the editor. |
| Restore | Recreate any temporary native files needed to reopen an edit. |
| Named versions | Report and preserve multiple named versions when the editor exposes them. |
| Automatic render | Render a selected version through an editor-owned engine when supported. |
| Manual export detection | Recognize a verified manual export as the selected render. |
| Resource handling | Identify required external resources and verify they can be recovered. |

Iris must not translate recipe semantics between editors. A recipe can be
expected to reproduce an image only with a compatible editor or engine and all
required resources available. Archival renders are the fallback when exact
future reproduction is important.

Temporary sidecars are allowed at restore or render time. Iris may remove one
only after the recipe and its resources are durably persisted and recoverable.
No permanent sidecar is a target, not proof that database-only storage is safe.

## Version and publication workflow

1. The user opens an original read-only in an external editor.
2. The adapter captures a native recipe and any required resources.
3. Iris stores a new revision under the edited source's virtual version.
4. The user selects a preferred version independently of the other versions.
5. Iris requests a render or accepts a detected manual export.
6. Iris atomically publishes the selected derived image to a configured output
   location.
7. Iris registers validated native history or relations; grouping may be used
   as a documented fallback.

Publication never overwrites the original. All virtual versions remain
available even though the proposed policy publishes only the preferred version
as a stable derived JPEG. Publication and native visibility are validation
gates, not completed features.

For a RAW+JPEG capture, Iris attaches the recipe to the source that was
actually edited. Editing the still image of a Live Photo must not imply that its
motion component was modified.

## Proposed REST contract

REST is the planned integration boundary, but no endpoint is implemented.
Required capability families are:

| Capability | Expected behavior |
|---|---|
| List versions | Return bounded version summaries for a stable media reference. |
| Read version | Return version metadata without filesystem paths or opaque database details. |
| Resolve preferred version | Return the selected version and an authorized media reference. |
| Render version | Start a long-running render and expose explicit job status. |
| Publish version | Start publication and report completion or failure. |

Exact paths, media delivery, pagination, authentication, authorization, error
formats, and OpenAPI definitions are undecided. The service must use stable
media references, reject unbounded work, require authenticated access, and
never expose arbitrary filesystem paths or raw SQL. Private images, recipe
contents, tokens, and personal metadata must not be logged. An MCP interface is
deferred unless a concrete integration need later justifies it.

## Open questions

- **Editor selection:** RapidRAW, Photolulu, Redlamp, ART, RawTherapee, and
  CalibRaw are candidates; none is selected or proven compatible.
- **Recipe roundtrip:** restore, reopen, and render behavior is unknown until
  tested with a real adapter and engine.
- **Native relations:** exact supported history and relationship semantics must
  be inspected for the installed catalog version.
- **Resource placement:** persistent storage for required large resources and
  its backup format are not designed.
- **API and deployment:** concrete endpoints, auth, workers, host limits, and
  service supervision are not fixed.
