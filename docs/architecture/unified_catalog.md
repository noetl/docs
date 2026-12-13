---
id: unified_catalog
title: "Unified Catalog (noetl/catalog)"
sidebar_label: Unified Catalog
description: The accepted unified catalog design for noetl/catalog and what it ships through v1.6.0 - identity types, reference grammar, canonical_digest, Lifecycle, VersionMeta, typed facades, ten v2 resource types, reader-only dependency and lineage edges, pointers and locators, the dependency resolver and Lock, version immutability, one resource type per path, and the gated Entity.meta and Lifecycle op.
---

# Unified Catalog (noetl/catalog)

[noetl/catalog](https://github.com/noetl/catalog) is NoETL's **internal** catalog: a
generic, event-sourced entity/attribute/relation catalog of NoETL's own objects
(playbooks first), stored in [EHDB](/docs/ehdb) and reached only through its
`/api/catalog/*` API. It is a separate service from the server's Postgres
`noetl.catalog` table described in [Catalog Resources](/docs/reference/catalog-resources).

:::note[Two catalogs]
The internal catalog holds the playbook that reads business data. It never holds the
business data. Domain data (hotels, orders, items) lives in external databases and APIs
and is read by playbook steps; it must not be pushed into this store.
:::

## Status (as of v1.6.0)

| Release | Change |
|---|---|
| — | [noetl/catalog#34](https://github.com/noetl/catalog/pull/34) (`7296dd9`): the accepted design and ADRs, [`design/unified-catalog.md`](https://github.com/noetl/catalog/blob/main/design/unified-catalog.md). Docs only. |
| — | [noetl/catalog#36](https://github.com/noetl/catalog/pull/36) (`0bd459b`): release image builds move off GitHub runners to local hosts (roadmap row R, ADR-4). CI only. |
| v1.1.0 | [noetl/catalog#37](https://github.com/noetl/catalog/pull/37) (`0d68521`): identity types, reference grammar and `canonical_digest` (roadmap PR 4). |
| v1.2.0 | [noetl/catalog#38](https://github.com/noetl/catalog/pull/38) (`77889e8`): `Lifecycle`, `VersionMeta`, six typed facades and the ten v2 resource types (roadmap PR 5). |
| v1.3.0 | [noetl/catalog#39](https://github.com/noetl/catalog/pull/39) (`de6059b`): reader-only `DependsOn`, `Produces` and `Consumes` relation kinds, `Provenance::Resolved` and `RelationOp.actor`, behind the `CATALOG_V2_WRITES` write gate (roadmap PR 6). |
| v1.4.0 | [noetl/catalog#40](https://github.com/noetl/catalog/pull/40) (`1e1c8b7`): `DatasetPointer`, `Locator`, `CredentialRef` and inline-credential refusal in `catalog-model` (roadmap PR 7). |
| v1.5.0 | [noetl/catalog#41](https://github.com/noetl/catalog/pull/41) (`50a25d0`): the dependency resolver, the `DependsOn` cycle check and the canonical `Lock`, in memory (roadmap PR 8). |
| v1.5.1 | [noetl/catalog#42](https://github.com/noetl/catalog/pull/42) (`d5edde7`): a registered `(path, version)` is immutable, and the `c2` reverse-key space is guarded (roadmap PR 9). |
| v1.5.2 | [noetl/catalog#43](https://github.com/noetl/catalog/pull/43) (`c8998dd`): a path has one resource type for its whole history (roadmap PR 10). |
| v1.6.0 | [noetl/catalog#44](https://github.com/noetl/catalog/pull/44) (`dba8c58`): `Entity.meta`, the `Lifecycle` op and `RevisionView`, as a gated reader release (roadmap PR 11). |

Current `main` is v1.6.0 (`dba8c58`). Roadmap PR 12 (publish and internal import) is
[noetl/catalog#45](https://github.com/noetl/catalog/pull/45), which is still open.

**Persisted format.** v1.1.0 and v1.2.0 add types to the EHDB-free `catalog-model` crate,
in memory, with no new persisted format. From v1.2.0 the existing type endpoints and ingest
treat the ten v2 names as known noetl types: `known_noetl_types` lists 16 names, and
declaring one of them stores its seeded flags as an ordinary type row. v1.3.0 and v1.6.0
add new persisted record shapes, but the store only **reads** them by default: writing any
v2 record needs `CATALOG_V2_WRITES=on`, which no release turns on by default yet. The gate
is read once, when the store opens (unless the embedder sets it explicitly with
`StoreConfig::with_v2_writes`), and only a trimmed, exact `on` enables it.

**API.** The existing `/api/catalog/*` routes and their response shapes are unchanged
through v1.6.0, apart from new 409 responses on `POST /api/catalog/objects` (v1.5.1 and
v1.5.2) and a 400 on the v1 relation routes for an endpoint in the reserved reverse-key
space (v1.5.1), and there is no `/api/catalog/v2/*` API yet. The v1 relation routes refuse the v2
kinds `depends_on`, `produces` and `consumes` as unknown kinds (400), and v1
registrations never carry `meta`. The store's new `transition_lifecycle`, `revisions`
and `revision` methods have no HTTP route.

**Still roadmap.** Publish, revision allocation and the digest/semver indices are PR 12;
tags and turning v2 writes on by default are PR 13; lock recording and `Resolved` edges are
PR 14; pointer storage and lineage are PR 15; the v2 read and write APIs are PRs 19 and 20.

## Design in brief

The design extends the existing catalog rather than replacing it:

- **No new dataset.** The store keeps its four EHDB datasets (`c1` entities to `c4`
  types). A new resource type is rows, not schema.
- **Two-part version identity (ADR-2).** The storage key stays `(path, revision: u32)`
  (persisted as `Entity.version`), compatible with the server's integer `version` and
  `catalog_id`. Each revision may carry one immutable semver label, unique per path.
- **Namespaces (ADR-5).** The first path segment is the namespace
  (`<ns>/tools/<kind>`, `<ns>/bundles/<name>`, `<ns>/locks/<rest>`). The `system`
  namespace is reserved, global and read-only for built-in definitions.
- **Pointers are metadata only (ADR-1).** `dataset`, `artifact` and `model` records hold
  a locator, a version or snapshot id, a schema fingerprint, a credential alias or
  `SecretRef` (never a value) and lineage edges, capped at 64 KiB. No rows, no column lists.
- **catalog-server stays a separate internal service (ADR-3).** noetl/server is its client
  and remains the public facade.
- **Release images are built on owner-designated local build hosts (ADR-4)** for amd64 and
  arm64, not on GitHub runners.

The full gap analysis, storage plan, API table and 26-PR roadmap are in
[`design/unified-catalog.md`](https://github.com/noetl/catalog/blob/main/design/unified-catalog.md).

## Identity and references (v1.1.0)

`catalog-model` adds `CatalogPath` (canonical `<namespace>/<rest>`, at most 512 bytes),
`Revision`, `Digest` (`sha256:<64 lowercase hex>`), `VersionSelector`, `CatalogRef` and
`SourceRef`.

A reference is `[catalog://]path[@selector][#sha256:…]`. The text after `@` is classified
deterministically:

| Text after `@` | Selector | Example |
|---|---|---|
| decimal digits only | `Revision` | `a/b@3` (always revision 3, never semver `3.0.0`) |
| `sha256:<64 hex>` | `Digest` | `a/b@sha256:…` |
| full `MAJOR.MINOR.PATCH[-pre][+build]` | `Semver` | `a/b@1.4.2` |
| starts with `^`, `~`, `=`, `<`, `>` or `*` | `Range` | `a/b@^1.4` |
| `latest` (or no `@`) | `Latest` | `a/b@latest` |
| `[a-z][a-z0-9._-]*`, at most 128 bytes, not `v` + digit | `Tag` | `a/b@prod` |

Anything else, including partial versions such as `@2.0`, is **rejected as ambiguous**
with a hint (`@2`, `@2.0.0` or `@^2.0`). Under the design's resolution rules, which the
in-memory resolver implements since v1.5.0, a trailing `#sha256:…` asserts the selected
revision's digest; resolution fails rather than falling back. A bare `sha256:…` resolves
only when the digest matches exactly one path.

The grammar is a superset of the server's `PlaybookRef` forms, except for non-canonical
paths the catalog refuses: single-segment paths, empty or `.` segments, a trailing `/`,
leading or trailing whitespace in a segment, `%` or `\`, a namespace outside
`[A-Za-z0-9_.-]+`, Unicode format characters, `@+3`, and references longer than 2048 bytes.

`canonical_digest(yaml)` returns the `sha256:` digest of the document's sorted-key JSON,
byte-identical to the server's playbook digest; 38 server test vectors pin the parity. It
sits next to the existing raw-bytes `content_sha256`, and the two are never conflated.

## Versions and lifecycle (v1.2.0)

`VersionMeta` holds a version's semver label, `canonical_digest`, optional bundle
`manifest_digest`, `media_type`, `api_version`, publisher id (`np-` + 32 hex), lock
digest, `ttl_until` for ephemeral playbooks, and `source`.

`Lifecycle` is `Draft`, `Published`, `Deprecated { replacement }` or
`Yanked { reason }`. Allowed transitions are `Draft → Published → Deprecated → Yanked`,
`Published → Yanked` and `Deprecated → Published`. `Yanked` is terminal. Under the
design's resolution rules (implemented by the in-memory resolver since v1.5.0), `Range` and `Latest` never pick a `Yanked` or `Draft` revision, while `Revision` and `Digest` still
resolve them so existing pins keep working. The legacy v1 `Archived` soft-delete is not a
lifecycle state.

Since v1.6.0, `Entity.meta` and lifecycle ops can be persisted behind the write gate; see
[Metadata and lifecycle persistence (v1.6.0)](#metadata-and-lifecycle-persistence-v160).

## Typed facades (v1.2.0)

Each facade is a validated view of one catalogued version that converts losslessly to and
from the generic parts (`to_parts` / `from_parts`). The store still never learns what a
playbook is.

| Facade | `resource_type` | Path | Content |
|---|---|---|---|
| `PlaybookVersion` | `playbook` | any canonical path | the playbook YAML |
| `ToolDef` | `tool` | `<ns>/tools/<kind>` | canonical JSON |
| `WasmModule` | `wasm_module` | the plugin path, for example `system/orchestrate` | canonical JSON |
| `Bundle` | `bundle` | `<ns>/bundles/<name>` | canonical JSON |
| `PublisherKey` | `publisher_key` | `<ns>/keys/<publisher id>` | canonical JSON |
| `TrustPolicy` | `trust_policy` | `<ns>/trust/policy` | canonical JSON |
| `LockVersion` (v1.5.0) | `lock` | `<ns>/locks/<root rest>` | the lock's canonical JSON |

Facades derive their facts as attributes under reserved `sys.` prefixes
(`sys.contract.*`, `sys.tool.*`, `sys.wasm.*`, `sys.bundle.*`, `sys.trust.key.*`,
`sys.trust.policy.*`, and `sys.lock.*` since v1.5.0) so that, once
facades are persisted, the existing reverse index can answer questions such as "which
tools are gated". A playbook's `sys.contract.*` facts are not authoritative for admission;
the server stays authoritative.

The facades are unchanged in v1.6.0: `typed::Parts` still carries `meta` and `lifecycle`
next to the entity, and `to_parts` leaves `entity.meta` empty. Copying `Parts.meta`
into the entity is deferred to a later roadmap step.

## Resource types

v1.2.0 declares ten v2 types next to the six v1 types: the five that noetl's own
`noetl.resource` schema seeds, plus `subscription`, which the server treats as a
first-class type but does not seed. All ten are catalogued and **not executable**.

| Type | Origin | Executable | Purpose |
|---|---|---:|---|
| `playbook`, `agent`, `subscription` | v1 | yes | NoETL's existing executable objects |
| `credential`, `mcp`, `memory` | v1 | no | NoETL's existing supporting objects |
| `tool` | v2 | no | Tool kind definition: admission, runtime, schemas, capabilities (never makes a kind admissible) |
| `wasm_module` | v2 | no | WASM plug-in module metadata; the bytes stay in the server |
| `bundle` | v2 | no | `noetl-bundle/1` playbook bundle, optionally signed |
| `schema` | v2 | no | Contract JSON Schema of a playbook or tool, never a business-data schema |
| `lock` | v2 | no | Canonical-JSON dependency lock of a resolved closure |
| `dataset` | v2 | no | Metadata-only pointer to a dataset |
| `artifact` | v2 | no | Metadata-only pointer to an object or artifact |
| `model` | v2 | no | Metadata-only pointer to a model |
| `publisher_key` | v2 | no | Publisher public key (public keys only) |
| `trust_policy` | v2 | no | Per-namespace bundle trust policy |

A resource type is not a tool kind: `tool` *describes* a kind, and `mcp` and `agent` stay
catalog resource types even though they are also flag-gated tool kinds.

## Dependency and lineage edges (v1.3.0)

`catalog-model` adds the `deps` module with `DependencySpec`, `Constraint` (`Any`,
`Revision`, `Semver`, `Tag` or `Digest`) and `DepRole` (`child_playbook`,
`wasm_plugin`, `mcp_server`, `agent_tool`, `bundle`, `dataset`, `credential`,
`tool_kind`). `DependencySpec` holds the `constraint`, `role`, `optional` and
`templated` flags and `via`, where in the source the reference was found.

- `RelationKind::DependsOn(DependencySpec)`: a declared dependency.
- `RelationKind::Produces` and `Consumes`: lineage between a playbook version and a
  `dataset`, `artifact` or `model` pointer.
- `Provenance::Resolved { at, lock }`: an edge pinned by a resolver, naming the lock's
  digest. It is not evidence of execution.
- `RelationOp.actor`: an optional actor on the relation op envelope, omitted when absent,
  so v1 records stay byte-identical.

These are **reader-only**: the store reads them, but writing them is refused with
`invalid identifier: v2 write refused: …` (an HTTP 400-class error) unless `CATALOG_V2_WRITES` is `on`, and
nothing is appended. The refusal happens in the store; no HTTP route reaches this path. The v1 relation routes refuse the new kinds whatever the gate says.
Recording `Resolved` edges and locks is roadmap PR 14; storing lineage is PR 15.

## Pointers and locators (v1.4.0)

`catalog_model::pointer` adds pure, in-memory types. Nothing dereferences a locator,
resolves a credential or writes to the store.

- `Locator`: a validated, normalized locator string, at most 2048 bytes. Accepted schemes
  are `noetl`, `gs`, `s3`, `az`, `minio+http`, `minio+https`, `https`, `db`, `ehdb`,
  `file`, `r2`, `iceberg` and `nats`; plaintext `http` is refused. `r2` and `iceberg`
  are catalog-only schemes marked as assumptions in the design. Beyond the credential
  check below, `Locator` parsing refuses characters outside printable ASCII (including
  control and format characters), fragments, `.`/`..` segments, malformed or
  non-canonical percent escapes (including encoded traversal), and, for `https`,
  loopback, private, link-local, metadata and `localhost` hosts.
- `refuse_inline_credentials()`: refuses userinfo, signed-URL and credential query keys,
  PEM markers and JWTs, including their percent-encoded forms. Error messages never echo
  the secret. `WasmModule.location` stays a `ModuleLocation`, but its
  constructor now runs this credential check, so a persisted location that contains credentials
  no longer decodes. Switching `ModuleLocation` to `Locator` is an open item awaiting
  owner sign-off.
- `CredentialRef`: either `{"alias": …}` or `{"secret": …}` with a
  `provider://path[#version]` reference. It never holds a value.
- `DatasetPointer`: the future content of a `dataset`, `artifact` or `model` entity. It
  holds the locator plus optional `version_id`, `content_digest`, `SchemaFingerprint`
  (a digest, a format and an optional column count, never column names), `media_type`,
  `auth` (`CredentialRef`), `Freshness` and `scope` (`step`, `execution`, `workflow`
  or `permanent`). Unknown fields are refused, which keeps rows and payloads out, and the
  content is capped at 64 KiB. Deserialization validates.

Storing pointers and their `Produces`/`Consumes` lineage is roadmap PR 15.

## Dependency resolver and locks (v1.5.0)

`catalog_model::deps` adds a pure, in-memory resolver over a `CandidateSource`
(`CandidateSet` is the in-memory one). It applies the design's selection rules to
`VersionSelector` and `Constraint`, builds a deterministic `DependsOn` closure and
refuses `DependsOn` cycles with `ResolveError::Cycle`, naming the cycle. A cycle through
at least one `Invokes` edge among closure members is reported in
`Resolution.invokes_cycles`, never refused: one cycle per strongly connected component. Templated, optional-missing and remote
`noetl://` dependencies are listed as unresolvable; a required dependency that fails to
resolve is an error. By default, a closure is limited to 4,096 paths and a depth of 32 (`ResolveLimits`).

A lock pins one revision per path. If declarations select different revisions of the same
path, resolution fails with a conflict. `Lock` has format `noetl-lock/1` and canonical
JSON content, with entries in one fixed topological order (dependencies first, the root
last). Locks are capped at 8 MiB, 16,384 entries and 16,384 unresolvable dependencies, and
the `LockVersion` facade places them at `<ns>/locks/<root rest>`.

Nothing records a lock or writes a `Resolved` edge (roadmap PR 14), and no endpoint serves
resolve or locks (PR 19).

## Store write rules (v1.5.1 and v1.5.2)

**Version immutability (v1.5.1).** A registered `(path, version)` is immutable, including
archived versions. Re-registering it with the same `content_sha256` is an idempotent
no-op that returns the original `op_seq`; different content is refused with
`already exists: …`. On `POST /api/catalog/objects`, the same content succeeds with 200 and
different content returns **409** (before v1.5.1 it was accepted and silently overwrote the recorded content). Bulk ingest reports a changed file at an
unchanged version as a `version conflict` skip and continues with the other files.
`assert_relation` and `retract_relation` also refuse relation endpoints in the reserved
`\u{1}to/` reverse-key space.

**One resource type per path (v1.5.2).** Registering an existing path under another
resource type is refused with `already exists: resource type conflict: …` (**409**), even
after every version of the path was archived. The check covers every registration ever
written for the path and runs before the immutability check. Types are compared
lowercased. A legacy path already recorded under two types before v1.5.2 reads unchanged
but is frozen for new registrations. Bulk ingest reports such a file as a `type conflict`
skip.

Neither release changes the persisted format.

## Metadata and lifecycle persistence (v1.6.0)

v1.6.0 is the Phase 2a reader release: the first release that can read every persisted v2
record shape.

- `Entity.meta: Option<VersionMeta>` is a new optional last field, omitted when absent.
- `EntityOpKind::Lifecycle { to, at, reason, actor }` records a lifecycle change.
  `EntityOp.actor` and `AttributeOp.actor` are optional envelope fields.
- The write gate now covers `c1` and `c3` as well as `c2`. With `CATALOG_V2_WRITES` off,
  a registration carrying `meta`, a lifecycle op, or any envelope `actor` is refused
  before anything is appended.
- `CatalogStore::transition_lifecycle` applies only legal transitions; `Yanked` is
  terminal and self-transitions are refused. The caller supplies `at`, as for archive.
- `CatalogStore::revisions(path)` and `revision(path, version)` return `RevisionView`s,
  archived revisions included. A view shows the folded `lifecycle` (`Published` when there
  is no lifecycle op), a distinct `archived`/`archived_at` flag (never shown as
  `Yanked`), and `canonical_digest` with `digest_status`: `meta`, `computed` or
  `legacy-raw-only`. This upcast happens at read time only; nothing is rewritten.
- v1 reads and routes ignore lifecycle ops, so a yanked revision still appears in them.
  Lifecycle-aware selection is PR 19's resolve.
- In v1.6.0, `Draft` cannot be reached through the store: every revision starts
  `Published`, and `Published → Draft` is illegal.

Adding the public `Entity.meta` field and the `Lifecycle` variant breaks Rust struct
literals and exhaustive matches downstream; the HTTP API is unchanged.

## See also

- [Catalog Resources](/docs/reference/catalog-resources) (the server's `noetl.catalog`)
- [MCP Catalog Architecture](/docs/architecture/mcp_catalog_architecture)
- [EHDB](/docs/ehdb)
- [Signed bundles in the noetl CLI](/docs/cli/bundles)
