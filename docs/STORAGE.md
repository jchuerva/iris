# Iris storage and durability

## Contract status

Iris expects a local SQLite catalog as the external metadata store and uses
its native image/property model without schema changes. The exact installed
schema, lifecycle behavior, payload limits, and concurrency guarantees are
unvalidated.

All JSON keys and formats described here are proposed. They do not authorize a
production write before the isolated catalog tests in
[Validation](VALIDATION.md) pass.

## Stores

| Store or location | Iris policy |
|---|---|
| `digikam4.db` | Expected authoritative catalog. Iris may use native tables and an Iris namespace only; no custom tables, triggers, or indexes. |
| Iris render cache | Derived and disposable. It must be rebuildable from a durable recipe and available original. |
| Original media | Read-only input. Iris never overwrites source pixels or source files. |
| Published output | Derived output, written only to a configured publication location. |
| Recipe resources | Required recovery input. Large resources need durable, backed-up storage if they cannot be stored safely in a catalog property. |
| Archival render | Keep a derived render when exact reproduction matters and compatible engines or resources are unavailable. |

Active SQLite databases must be on local filesystem storage rather than a
network-mounted database file. Journal settings must not be changed without
validation.

## Catalog namespace

The proposed names are:

| Property key | Purpose |
|---|---|
| `iris.manifest` | Proposed root envelope for Iris state. Its exact fields are undecided. |
| `iris.version.<id>.metadata` | Metadata for one virtual version. |
| `iris.version.<id>.revision.<n>` | One immutable recipe revision. |

Only Iris-prefixed keys are owned by this service. Their existence does not
guarantee third-party lifecycle stability. Physical image deletion may affect
properties, and copies may inherit them; rescans, moves, copies, deletion, and
catalog upgrades all require tests.

## Recipe record

Use versioned JSON envelopes. The exact envelope schema and lossless recipe
encoding remain undecided. A revision must contain or reference:

- the exact opaque editor-native recipe bytes;
- the editor and compatible engine version;
- a fingerprint of the edited source;
- a manifest of required resources;
- a stable revision identifier.

Exact bytes and resources must survive storage and restore without semantic
translation. Small resources may be inline in a proposed envelope; required
large resources need a separate durable and backed-up location. The content
addressing scheme is not selected.

Manifest and revision updates must be atomic. A failed write must leave either
the previous complete state or a new complete state, never a partially updated
manifest that references a missing revision.

## Media identity

Numeric catalog image IDs are not assumed stable across reimport. To reconcile
an edit, Iris must use a combination of:

- source fingerprint;
- collection and path identity;
- a stable edit identifier.

A matching hash alone does not prove that two records are the same logical
asset. Recipes must attach to the source that was actually edited. Native
relations may be used only after their behavior is verified; grouping is a
fallback that must not be treated as proof of a same-capture relationship.

## Temporary files and resources

Restore temporary sidecars before reopening an edit, then verify the editor can
consume them. Remove temporary files only after:

1. the exact recipe is durably stored;
2. every required resource is known and recoverable;
3. the stored state can be restored and verified.

Iris must not depend on a sole sidecar copy. If a required resource cannot be
durably preserved, the service must fail explicitly rather than report a
recoverable recipe.

## Publication

The proposed policy keeps all virtual versions and publishes only the preferred
version as a stable derived JPEG. Publication must:

- write to a controlled output location;
- use atomic replacement where supported;
- verify the output before reporting success;
- leave the original unchanged;
- preserve the source, recipe revisions, and preferred-version record.

Published files are derived. They must not be treated as a duplicate source for
further editing or as the only copy of an important render.

## Transactions, backup, and recovery

- Keep catalog transactions short and bounded by busy retries.
- Check source identity before writing a recipe or version reference.
- Never hold a catalog write transaction during rendering or other long work.
- Do not change catalog journal settings without isolated testing.
- Back up SQLite through a consistent database backup mechanism, not by copying
  a live main file alone.
- Export recoverable Iris recipe archives as backups, not as a second active
  catalog.
- Back up required recipe resources and archival renders.
- Test restoration into an isolated catalog before relying on a database-only
  recipe.

An unavailable media location must not be interpreted as a deletion. Publication
and render jobs should fail or retry explicitly and must not discard catalog
state or the previous successful output.

## Unresolved storage questions

- Which native catalog version and property lifecycle guarantees are required?
- What are the safe payload and transaction-size limits for recipe properties?
- What lossless encoding should hold native recipe bytes?
- Where should large required resources be stored and how are they addressed?
- How are recipe backups restored after a catalog ID change or reimport?
- Which native history and relation records preserve intended visibility?
