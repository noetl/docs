---
sidebar_position: 31
title: Event-Sourced Runtime Implementation Status
description: Where the event-sourced distributed runtime stands on the Rust server, worker and tools, checked against noetl/server v4.10.4, noetl/worker v7.0.11 and noetl/tools v6.4.2/v6.5.0.
---

# Event-Sourced Runtime Implementation Status

This page records what the event-sourced distributed runtime looks like on the current Rust
platform. It is the status companion to the
[NoETL Distributed Runtime + Event-Sourced Shared Memory Spec](./noetl_distributed_runtime_spec.md),
which describes the design and the Python-era implementation history. Checked against
noetl/server v4.10.4 (`58e5e8a`), noetl/worker v7.0.11 (`1793310`) and noetl/tools v6.5.0
(`5041583`; worker v7.0.11 links noetl-tools 6.4.2, whose `src/arrow_codec.rs` is unchanged in 6.5.0), plus the `noetl-arrow-cache` 0.1.0 crate, on 2026-12-17.
Tracking: [noetl/docs#239](https://github.com/noetl/docs/issues/239) (docs) and
[noetl/server#646](https://github.com/noetl/server/issues/646) (implementation, still open).

## Why a separate status page

- The spec's status sections (§0, §0.1 and §0.3) close out Phases 0 to 6 as done on 2026-05-23. That
  close-out describes the Python platform, which noetl/noetl removed in `25bef859`
  (2026-08-30). Its trackers, source anchors (§14) and commands point at `noetl/noetl`
  Python modules such as `python -m noetl.projector` and `noetl/worker/cursor_worker.py`.
- Both tracking issues were moved on 2026-12-06 because the Python runtime was retired:
  the implementation tracker to noetl/server (#646) and the docs companion to noetl/docs (#239).
- The Rust server kept parts of the design, re-implemented parts differently, and dropped
  others. The table below separates those cases so the spec's "done" is not read as the
  current state.

## Summary

File paths in the Evidence column are in noetl/server unless another repository is named.

| Spec area | State on the Rust platform | Evidence |
|---|---|---|
| Event log as replay authority | **Kept.** `noetl.event` in PostgreSQL is the system of record. The EHDB event-log tier is a mirror, not the read authority. | [Architecture overview](../getting-started/architecture.md) |
| Event envelope columns (tenant/org, stream, aggregate, schema, idempotency, payload ref, checksum) | **Schema kept, mostly unfilled.** See [Event envelope columns](#event-envelope-columns) below. | `db/ddl/postgres/schema_ddl.sql`, `src/handlers/event_write.rs`, `src/services/internal.rs` |
| Stage and frame tables (`noetl.stage`, `noetl.frame`) | **Schema only.** Both tables and `noetl.event.stage_id` / `frame_id` are in the DDL, but no Rust server code reads or writes `noetl.stage` or `noetl.frame`. | `db/ddl/postgres/schema_ddl.sql` |
| Replay API `GET /api/replay/state` | **Ported to Rust**, starting June 2026 (noetl/server#148), with limits listed below. | `src/handlers/replay.rs`, `src/services/replay.rs` |
| Frame-shaped cursor loops (`loop.spec.frame`) | **Partly kept, redesigned.** The orchestrator supplies `max_rows` to the playbook's claim SQL as `__frame_max_rows`, for the claim SQL to enforce, and tracks frames in its folded state. The cursor runtime does not use the schema-only `noetl.stage` / `noetl.frame` tables, and there are no frame leases or frame lifecycle events. | `orchestrate-core/src/playbook.rs`, `orchestrate-core/src/parse.rs`, `orchestrate-core/src/commands.rs`, `orchestrate-core/src/orchestrator.rs`, `orchestrate-core/src/state.rs` |
| Frame claim / heartbeat / commit API | **Not present.** The server registers no `/api/stages/{stage_id}/frames/*` routes. | `src/main.rs` |
| Transactional outbox (`noetl.outbox`) to NATS | **Not active.** The table and the `/api/internal/outbox/*` endpoints exist, but no server code inserts outbox rows, and the NATS command and event transport it published to is removed from the server and worker (the worker still links `async-nats` for other paths such as the spool and state builder). | `db/ddl/postgres/schema_ddl.sql`, `src/main.rs`, `src/handlers/internal.rs`, `NATS-REMOVAL.md`, noetl/worker `NATS-REMOVAL.md` |
| Projector StatefulSet behind NATS durable consumers | **Replaced.** The NATS command and event transport is removed. Commands and events move over EHDB buses, and the system projector recomputes `noetl.projection_snapshot` through `POST /api/internal/projection/advance`. | `NATS-REMOVAL.md`, `src/main.rs` |
| Arrow IPC shared-memory tier (Tier 1.5, §6) | **Producer side only.** The Rust worker stages oversized `call.done` results in a same-node `ArrowIpcSharedMemoryCache` and attaches an `IpcHint`, but no code in the worker, server or tools reads a hint back from shared memory. See [Arrow IPC shared-memory tier (§6)](#arrow-ipc-shared-memory-tier-6) below. | noetl/worker `src/worker.rs`, `src/executor/command.rs`, `noetl-arrow-cache` 0.1.0 |
| Projection store port (§7) | **Not present as a port.** Orchestrator state snapshots live in `noetl.projection_snapshot`; the EHDB projection tier is a gated mirror. See [Store abstractions (§7 to §9)](#store-abstractions-7-to-9) below. | `src/services/orch_snapshot.rs`, `src/handlers/ehdb_projection_read.rs` |
| Event store port (§8) | **Not present.** No event-store port or adapter layer; `noetl.event` in PostgreSQL is written directly, or through the EHDB event bus and materializer when publish-only ingest is on with an event transport configured. | `src/handlers/event_write.rs` |
| Payload store port (§9) | **Not present as a port.** Durable payloads go to `noetl.result_store` in PostgreSQL (while dual-write is on, the default) and, when a result-tier writer is enabled, to a server-mediated object store (PostgreSQL or GCS). | `src/services/result_store.rs`, `src/services/object_backend.rs` |
| Event chain by `prev_event_id` (later addition, not in the original spec) | **Present; chain-following advance gated.** Events carry a `prev_event_id` link. Chain-following advance is off by default and needs **both** `NOETL_CHAIN_ADVANCE` and `NOETL_CHAIN_SOURCE`: `postgres` (or `pg`) follows the chain in PostgreSQL, and `chain` (or `chain_store`) reads the EHDB chain store. If the chain store is selected while `NOETL_CHAIN_POPULATE` is off, the server logs a warning and resolves to off. | [EHDB storage: the chain store](../ehdb/storage.md#the-chain-store), `src/db/queries/event_chain.rs` |

## Replay API on the Rust server

`GET /api/replay/state` folds one execution's `noetl.event` rows, ordered by ascending
`event_id`, into a deterministic state and returns it as JSON.

| Query parameter | Default | Behaviour |
|---|---|---|
| `execution_id` | required | Execution to replay. Reads route to the execution's shard. |
| `tenant_id`, `organization_id` | `default` | Copied into the response. The event query filters by `execution_id` only. |
| `as_of_event_id`, `as_of_position`, `as_of_time` | none | At most one may be set; more than one returns HTTP 400. `as_of_position` is treated as an alias of `as_of_event_id`. All bounds are inclusive. `as_of_time` compares against the row `created_at`, not the envelope `event_time` column. |
| `projection` | `all` | One of `execution`, `stage`, `frame`, `command`, `business_object`, `loop`, `all`; any other value returns HTTP 400. The value is recorded in the response, but every projection map is folded and returned regardless. |
| `limit` | `10000` | Clamped to `1..=100000`. Events are read oldest first, so events past the limit (the newest ones) are not folded, and a long execution can then show an earlier status. The response has no truncation flag; if `event_count` equals the clamped limit, the result may be cut. |
| `resolve_payloads` | `false` | Accepted but ignored. |

The response contains `tenant_id`, `organization_id`, `execution_id`, `projection`, `event_count`, `last_event_id`, `last_event_type`, `execution`, and the `stages`, `frames`, `commands`,
`business_objects` and `loops` maps, a top-level SHA-256 `checksum`, and
`projection_checksums` with one SHA-256 per projection. Payload references come from each
event's `result.reference` and are listed under `execution.payload_refs`. Their summaries are derived from the reference itself
without reading the payload.

Limits compared with the Python Phase 0 design in the spec:

- **No snapshot seeding through the endpoint.** The fold library supports a snapshot seed and
  a base state, but the HTTP path always folds from the execution's events.
- **No upcaster registry.** The state type has an `upcaster_registry_digest` field, but the
  endpoint never sets it, so it is omitted from the response, and the server has no upcaster
  registry.
- **Stage and frame maps are empty for Rust-run executions.** Stage and frame entries are built
  only from events that carry `stage_id` / `frame_id` in those columns, as `aggregate_type`
  `stage` or `frame`, or as `meta.stage_id` / `meta.frame_id`. No server insert writes those
  columns, and the Rust orchestrator records the cursor frame as `meta.cursor.frame` and does
  not emit the `stage.*` and `frame.*` lifecycle events that the Python runtime used.

## Cursor loops and frames on the Rust platform

- `loop.spec.frame` is accepted with `max_rows`, `max_seconds`, `max_bytes`,
  `lease_seconds`, `heartbeat_seconds`, `row_concurrency` and `process`.
- Only `max_rows` and `row_concurrency` are read: the orchestrator injects
  `max_rows` into the claim render context as `__frame_max_rows`, and the claim SQL enforces
  the cap only if it uses that value (for example in `LIMIT {{ __frame_max_rows }}`). The parser warns that
  `max_seconds`, `max_bytes`, `lease_seconds`, `heartbeat_seconds` and `process` are
  advisory only, and that reclaiming stale rows is up to the claim SQL.
- `max_rows` and `row_concurrency` may be templates. They are resolved once at cursor-loop
  entry (noetl/server#617).
- Each claim command carries `metadata.cursor = {phase: "claim", step, frame}`, and body
  commands carry the frame and row coordinate that the worker uses for result locations.
- Frame progress lives in the orchestrator's folded step state (`cursor_frames`), which is
  rebuilt from the event log, not in `noetl.frame`.

## Event envelope columns

The DDL adds the event-sourced envelope columns to `noetl.event` as additive `ALTER TABLE`
statements. The server has six event `INSERT` sites (`src/handlers/event_write.rs`,
`src/handlers/events.rs` twice, `src/handlers/internal.rs`, `src/services/internal.rs` and
`src/db/queries/event.rs`). What they write:

- **Written by every insert site:** the `prev_event_id` chain link.
- **Written by one site only:** `tenant_id` and `organization_id`, by the event-bus sink that
  persists published events to PostgreSQL (`src/services/internal.rs`). They fall back to
  `default` when the envelope omits them.
- **Not written by any insert site:** `stream_id`, `stream_version`, `aggregate_id`,
  `aggregate_type`, `schema_name`, `idempotency_key`, `payload_ref`,
  `envelope_checksum`, `producer`, `causation_id` and `correlation_id`.
- **Filled only by the database default:** `event_time` and `ingest_time` (`now()`), and
  `schema_version` (`1`).

## Arrow IPC shared-memory tier (§6)

The spec's Tier 1.5 stores Arrow IPC frame captures in POSIX shared memory, with a nested
`IpcHint` on the durable reference, and has consumers try the hint before the durable read.

**Producer side (present).**

- Each worker process creates one `ArrowIpcSharedMemoryCache` from the `noetl-arrow-cache`
  0.1.0 crate (noetl/worker `src/worker.rs`). The crate uses POSIX `shm_open` + `mmap` and
  copies the payload bytes into the region as-is. It does not use `memfd_create`, and it writes
  no `NOETLIPC` header.
- The cache applies to `call.done` results whose serialized context exceeds the inline budget,
  `NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES` (default 100 KiB), except results of the
  `__orchestrate__` step, which always stay inline. It is not tied to cursor frames or
  `loop.spec.frame`.
- Tabular results (`{columns, rows}`) are staged as Arrow IPC stream bytes with media type
  `application/vnd.apache.arrow.stream`. Other results are staged as JSON bytes
  (`application/json`). The `schema_digest` on the hint is the literal `arrow` or `json`,
  not a hash of the Arrow schema.
- The durable write goes to `PUT /api/result/{execution_id}` as JSON. Normally the event carries
  a `ResultRef` with a `noetl://` URI and a nested `ipc` hint. If the shared-memory write
  fails, the `ResultRef` is sent without `ipc`. If the durable write fails but shared memory
  succeeds, the event carries a bare `IpcHint`, which other nodes cannot read. If both fail, the
  event carries only `status`.
- Defaults in the crate: budget 256 MiB per worker process (`NOETL_IPC_CACHE_BUDGET_BYTES`),
  lease 60 s. Before each
  write the cache sweeps expired entries and evicts the entries closest to expiry until the new
  payload fits. The spec's defaults were 1 GB per node and lease plus 30 s grace.

**Consumer side (not present).**

- The crate's `get` refuses expired hints and hints from another node. But no code in
  noetl/worker, noetl/server or noetl/tools calls it: the worker only calls `put_arrow_ipc`.
  Readers resolve the durable `ResultRef` instead.
- The replay fold reads `ipc` metadata only to fill payload summaries, and only from
  `reference.rows_ref.ipc`, the Python-era layout (`src/services/replay.rs`). The Rust worker
  writes the hint at `reference.ipc`, so replay does not read Rust-produced hints either.
- The server treats a bare `arrow_ipc` reference as having no resolvable durable ref
  (`src/handlers/events.rs`, `find_noetl_ref`).
- None of the `noetl_storage_ipc_*` metrics from the Python implementation were found in the
  server or worker.

So in the worker, server and tools the shared-memory tier is written but not read. It adds no same-node
fast path today.

## Store abstractions (§7 to §9)

The spec defines port/adapter interfaces for projections, events and payloads, with PostgreSQL as
the reference adapter for projections and events, and S3 as the reference adapter for payloads,
and other backends selected by configuration. The Rust server has none of
these ports: there is no `EventStore`, `ProjectionStore` or `PayloadStore` trait. Storage is
reached through concrete PostgreSQL queries, the EHDB tiers and one object-store backend switch.

### Projection (§7)

- There is no separate projector process fed by NATS durable consumers. The system projector
  playbook asks the server to recompute snapshots through
  `POST /api/internal/projection/advance`.
- Orchestrator state snapshots are stored in `noetl.projection_snapshot`
  (`src/services/orch_snapshot.rs`, `aggregate_type = "orchestrator_workflow_state"`). A
  rebuild loads the latest snapshot and folds only newer events.
- The `noetl.projection` table is still in the DDL, but the server code has no writer for it.
- The EHDB projection tier mirrors snapshots. `NOETL_EHDB_PROJECTION_READ_SOURCE` selects the
  read source: `postgres` (default), `verify`, `tier` or `wal`. In `verify` and `tier`
  mode, a snapshot that might be wrong is demoted to the PostgreSQL snapshot. In `wal` mode,
  PostgreSQL is only the verifier, never the source or fallback; a refused read means that pass
  does not advance the execution, and the reconciler drives it again
  (`src/handlers/ehdb_projection_read.rs`).

### Event store (§8)

- `noetl.event` in PostgreSQL is the event store and the replay authority.
- With `NOETL_EVENT_INGEST_PUBLISH_ONLY` on (default off) and an EHDB event transport
  configured, the server publishes events to the EHDB event bus instead of inserting them, and
  the materializer becomes the only writer of
  `noetl.event` for those executions (`src/handlers/event_write.rs`). System-pool playbooks
  (catalog paths under `system/`) are excluded and are still inserted directly. Without a
  configured transport the server falls
  back to the synchronous insert (`src/main.rs`). This is a transport switch, not an adapter
  port.
- Archival of the EHDB event-log tier to a GCS bucket (`NOETL_EHDB_ARCHIVE_ENABLED`,
  `NOETL_EHDB_ARCHIVE_BUCKET`) is configured separately and is off by default
  (`src/services/event_archive.rs`).

### Payload store (§9)

- While `NOETL_RESULT_STORE_DUAL_WRITE` is on (the default), over-budget results are stored
  durably in `noetl.result_store` in PostgreSQL as JSON, keyed by
  a generated `result_id` and addressed as `noetl://execution/<eid>/result/<name>/<id>`. The
  SHA-256 is recorded but is not the key, so identical payloads are not deduplicated
  (`src/db/queries/result_store.rs`).
- With `NOETL_RESULT_STORE_DUAL_WRITE=false`, the server mints the same reference but skips the
  `noetl.result_store` insert. Results are then served from the object-store result tier, which
  is only populated when a result-tier writer is enabled in the worker
  (`src/handlers/result_store.rs`).
- The Feather/JSON result tier lives in a server-mediated object store
  (`PUT/GET /api/internal/objects/{*key}`). `NOETL_OBJECT_STORE_BACKEND` selects `postgres`
  (default, bytes in `noetl.object_store`) or `gcs`. This result-tier backend has no S3 or Azure
  option (`src/services/object_backend.rs`).
- The worker's result materializer writes the tier from the event feed. It starts when
  `NOETL_RESULT_MATERIALIZER_ENABLED`, `NOETL_RESULT_MINT_AUTHORITATIVE` or
  `NOETL_RESULT_TIER_DR` is set (all default off; `NOETL_RESULT_TIER_DR` alone runs it in
  verify-and-repair mode). Producer staging (`NOETL_RESULT_PRODUCER_STAGE`) is default off.
  Resolve-by-URI reads run when `NOETL_RESULT_URI_RESOLVE` or `NOETL_RESULT_MINT_AUTHORITATIVE`
  is set (both default off) (noetl/worker `src/result_materializer.rs`,
  `src/result_producer_stage.rs`, `src/result_resolver.rs`). See
  [Event WAL and Derivable Result Storage](../architecture/event_wal_and_derivable_storage.md).
- A result-tier garbage collector exists behind `NOETL_RESULT_TIER_GC` (default off) and defaults
  to dry run (`src/handlers/result_tier.rs`).
- The worker can route platform objects through the EHDB object engine with `NOETL_EHDB_OBJECT`
  (`off` by default, `shadow` or `primary`). `primary` does not serve objects from the EHDB
  tier: both `shadow` and `primary` arm the live mirror (noetl/worker `src/ehdb/object.rs`,
  `src/ehdb/primary_serve.rs`).

## Still open

- noetl/server#646 is open, and no Rust equivalent exists yet for the stage/frame control
  plane, the frame lifecycle API, or replay snapshot and upcaster support through the endpoint.
- The spec's Python-era status content is now flagged by a caution note, but it has not been
  rewritten as a historical record.
- The Arrow IPC shared-memory tier (§6) is written by the worker but has no reader in the
  worker, server or tools. Whether a reader is planned is an implementation decision for noetl/server#646.
- The port/adapter layer for projections, events and payloads (§7 to §9) does not exist in the
  Rust server. Storage backends are concrete implementations plus the object-store switch.
