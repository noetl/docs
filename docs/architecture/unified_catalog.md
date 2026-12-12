---
id: unified_catalog
title: "Unified Catalog (noetl/catalog)"
sidebar_label: Unified Catalog
description: The accepted unified catalog design for noetl/catalog and what catalog-model ships in v1.1.0 and v1.2.0 - identity types, reference grammar, canonical_digest, Lifecycle, VersionMeta, typed facades and ten v2 resource types.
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

## Status (as of v1.2.0)

| Release | Change |
|---|---|
| — | [noetl/catalog#34](https://github.com/noetl/catalog/pull/34) (`7296dd9`): the accepted design and ADRs, [`design/unified-catalog.md`](https://github.com/noetl/catalog/blob/main/design/unified-catalog.md). Docs only. |
| — | [noetl/catalog#36](https://github.com/noetl/catalog/pull/36) (`0bd459b`): release image builds move off GitHub runners to local hosts (roadmap row R, ADR-4). CI only. |
| v1.1.0 | [noetl/catalog#37](https://github.com/noetl/catalog/pull/37) (`0d68521`): identity types, reference grammar and `canonical_digest` (roadmap PR 4). |
| v1.2.0 | [noetl/catalog#38](https://github.com/noetl/catalog/pull/38) (`77889e8`): `Lifecycle`, `VersionMeta`, six typed facades and the ten v2 resource types (roadmap PR 5). |

Both releases add types to the EHDB-free `catalog-model` crate, in memory. The routes stay
the same, but from v1.2.0 the existing type endpoints and ingest treat the ten v2 names as
known noetl types: `known_noetl_types` lists 16 names, and declaring one of them stores its
seeded flags as an ordinary type row. **In v1.2.0 no new persisted format exists**:
`VersionMeta`, lifecycle and facades are in memory only, the existing `/api/catalog/*` routes are unchanged, and there is no
`/api/catalog/v2/*` API yet. Persistence of `VersionMeta` and the lifecycle op is
planned for roadmap PR 11; the resolver is PR 8; the v2 read and write APIs are PRs 19 and 20.

v1.3.0 ([noetl/catalog#39](https://github.com/noetl/catalog/pull/39), `de6059b`, roadmap PR 6),
tagged later the same day, adds `DependsOn`, `Produces` and `Consumes` relation kinds,
`Provenance::Resolved` and `RelationOp.actor`. They can be read, and writing them is refused
unless `CATALOG_V2_WRITES` is enabled (off by default). It is not covered further on this page yet.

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
with a hint (`@2`, `@2.0.0` or `@^2.0`). Under the design (resolver: roadmap PR 8, not
shipped yet), a trailing `#sha256:…` asserts the selected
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
design's resolution rules (roadmap PR 8), `Range` and `Latest` never pick a `Yanked` or `Draft` revision, while `Revision` and `Digest` still
resolve them so existing pins keep working. The legacy v1 `Archived` soft-delete is not a
lifecycle state.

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

Facades derive their facts as attributes under reserved `sys.` prefixes
(`sys.contract.*`, `sys.tool.*`, `sys.wasm.*`, `sys.bundle.*`, `sys.trust.key.*`,
`sys.trust.policy.*`) so that, once
facades are persisted (roadmap PR 11 onward), the existing reverse index can answer questions such as "which
tools are gated". A playbook's `sys.contract.*` facts are not authoritative for admission;
the server stays authoritative.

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

## See also

- [Catalog Resources](/docs/reference/catalog-resources) (the server's `noetl.catalog`)
- [MCP Catalog Architecture](/docs/architecture/mcp_catalog_architecture)
- [EHDB](/docs/ehdb)
- [Signed bundles in the noetl CLI](/docs/cli/bundles)
