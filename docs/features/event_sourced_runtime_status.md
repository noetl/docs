---
sidebar_position: 31
title: Event-Sourced Runtime Implementation Status
description: Where the event-sourced distributed runtime stands on the Rust server and worker, checked mainly against noetl/server v4.10.3, with partial checks of noetl/worker v7.0.11.
---

# Event-Sourced Runtime Implementation Status

This page records what the event-sourced distributed runtime looks like on the current Rust
platform. It is the status companion to the
[NoETL Distributed Runtime + Event-Sourced Shared Memory Spec](./noetl_distributed_runtime_spec.md),
which describes the design and the Python-era implementation history. Checked mainly against
noetl/server v4.10.3 (`2a14683`), with partial checks of noetl/worker v7.0.11 (`1793310`), on 2026-12-16.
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
| Event envelope columns (tenant/org, stream, aggregate, schema, idempotency, payload ref, checksum) | **Schema kept, mostly unfilled.** The columns exist as additive `ALTER TABLE` statements. None of the server's event `INSERT` statements writes `stream_*`, `aggregate_*`, `schema_*`, `idempotency_key`, `payload_ref` or `envelope_checksum`. The same holds for `producer`, `causation_id` and `correlation_id`, and `event_time` and `ingest_time` are filled only by their database default `now()`. Only `tenant_id` and `organization_id` are written, by the event-bus sink that persists published events to PostgreSQL, and fall back to `default` when the envelope omits them. Every insert site writes the `prev_event_id` chain link. | `db/ddl/postgres/schema_ddl.sql`, `src/handlers/event_write.rs`, `src/services/internal.rs`, `src/handlers/internal.rs`, `src/handlers/events.rs`, `src/db/queries/event.rs` |
| Stage and frame tables (`noetl.stage`, `noetl.frame`) | **Schema only.** Both tables and `noetl.event.stage_id` / `frame_id` are in the DDL, but no Rust server code reads or writes `noetl.stage` or `noetl.frame`. | `db/ddl/postgres/schema_ddl.sql` |
| Replay API `GET /api/replay/state` | **Ported to Rust**, starting June 2026 (noetl/server#148), with limits listed below. | `src/handlers/replay.rs`, `src/services/replay.rs` |
| Frame-shaped cursor loops (`loop.spec.frame`) | **Partly kept, redesigned.** The orchestrator supplies `max_rows` to the playbook's claim SQL as `__frame_max_rows`, for the claim SQL to enforce, and tracks frames in its folded state. The cursor runtime does not use the schema-only `noetl.stage` / `noetl.frame` tables, and there are no frame leases or frame lifecycle events. | `orchestrate-core/src/playbook.rs`, `orchestrate-core/src/parse.rs`, `orchestrate-core/src/commands.rs`, `orchestrate-core/src/orchestrator.rs`, `orchestrate-core/src/state.rs` |
| Frame claim / heartbeat / commit API | **Not present.** The server registers no `/api/stages/{stage_id}/frames/*` routes. | `src/main.rs` |
| Transactional outbox (`noetl.outbox`) to NATS | **Not active.** The table and the `/api/internal/outbox/*` endpoints exist, but no server code inserts outbox rows, and the NATS command and event transport it published to is removed from the server and worker (the worker still links `async-nats` for other paths such as the spool and state builder). | `db/ddl/postgres/schema_ddl.sql`, `src/main.rs`, `src/handlers/internal.rs`, `NATS-REMOVAL.md`, noetl/worker `NATS-REMOVAL.md` |
| Projector StatefulSet behind NATS durable consumers | **Replaced.** The NATS command and event transport is removed. Commands and events move over EHDB buses, and the system projector recomputes `noetl.projection_snapshot` through `POST /api/internal/projection/advance`. | `NATS-REMOVAL.md`, `src/main.rs` |
| Arrow IPC shared-memory tier (Tier 1.5) | **Present in a different form, partly checked.** The Rust worker keeps a same-node `ArrowIpcSharedMemoryCache` for `call.done` results that exceed the bus inline budget, and the event payload normally carries a durable `ResultRef` (`noetl://` URI) with a nested `IpcHint` for same-node reads. Whether this matches the spec's frame-capture design in §6 was not checked. | noetl/worker `src/worker.rs`, `src/executor/command.rs` |
| Event chain by `prev_event_id` (later addition, not in the original spec) | **Present; chain-following advance gated.** Events carry a `prev_event_id` link. Chain-following advance is off by default. With `NOETL_CHAIN_ADVANCE` set, `NOETL_CHAIN_SOURCE=postgres` (or `pg`) follows the chain in PostgreSQL; reading the EHDB chain store instead needs `NOETL_CHAIN_SOURCE=chain` (or `chain_store`) together with `NOETL_CHAIN_POPULATE`. | [EHDB storage: the chain store](../ehdb/storage.md#the-chain-store), `src/db/queries/event_chain.rs` |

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

## Still open

- noetl/server#646 is open, and no Rust equivalent exists yet for the stage/frame control
  plane, the frame lifecycle API, or replay snapshot and upcaster support through the endpoint.
- The spec's Python-era status content is now flagged by a caution note, but it has not been
  rewritten as a historical record.
- The Arrow IPC shared-memory tier (§6) has only been partly checked against the Rust worker,
  and the pluggable store adapters (§7 to §9) have not been re-checked against the Rust server.
