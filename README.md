# Iris

Iris is a planned service for preserving non-destructive photo edits,
managing virtual versions, and publishing a selected edit without changing the
original.

## Status

This repository currently contains design documentation only. Its implementation
language has not been selected. The contracts below are design intent, not
implemented or validated behavior.

## Scope

Iris owns:

- integration with interchangeable, external photo editors;
- capture and restore of exact, editor-native edit recipes;
- virtual versions, revisions, and the preferred-version selection;
- rendering and publication of derived images;
- the Iris REST interface for clients.

Iris does not own a custom editor or image-processing engine. It must not alter
source images, modify the catalog's native schema, or depend on permanent
editor sidecars. It is an independent local service, not a catalog plugin or
fork.

## External contracts

- **Catalog:** a local, version-sensitive SQLite catalog exposes native image
  identity and namespaced application properties. External writes remain
  unvalidated until integration tests prove them safe.
- **Editor:** an adapter captures opaque recipe data, restores temporary native
  files, and reports optional rendering and resource capabilities. Iris does
  not translate recipes between editors.
- **Media storage:** Iris reads originals without changing them and writes only
  to configured derived-output locations. Filesystem paths are never returned
  directly through the API.
- **Clients:** a proposed REST interface exposes versions and render/publish
  operations. Paths, authentication, pagination, errors, and OpenAPI details
  are not fixed; MCP is deferred.

## Core rules

1. Preserve exact recipe bytes and the compatible editor or engine version.
2. Keep every virtual version even when only one derived image is published.
3. Prove persistence and recovery before removing temporary files.
4. Reconcile edit records with source identity rather than numeric catalog IDs
   alone.
5. Keep the render cache disposable; original media and recoverable recipes are
   the durable inputs.

## Project documentation

- [Architecture](docs/ARCHITECTURE.md) - service boundaries, workflow, editor
  adapters, and proposed API capabilities.
- [Storage](docs/STORAGE.md) - recipe records, catalog namespace, identity, and
  durability rules.
- [Validation](docs/VALIDATION.md) - isolated checks required before production
  use and their current `NOT RUN` status.

The editor selection, native catalog lifecycle guarantees, JSON encoding,
resource storage, and production deployment are still undecided.
