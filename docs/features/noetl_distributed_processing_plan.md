---
sidebar_position: 40
title: NoETL Distributed Processing Enhancement Plan
description: Phased plan for correctness, storage, fan-out, communication, and observability improvements to NoETL's distributed server-worker architecture
---

:::caution[Python-era enhancement plan]
The sections from [Python-era distributed processing plan](#python-era-distributed-processing-plan) to the end of the
page are a phased enhancement plan written for the Python-era platform, which noetl/noetl removed in
`25bef859` (2026-08-30). Several of its items, such as the NATS KV loop state, the
`trg_execution_state_upsert` trigger, the plan's NATS worker-to-server event transport, and the S3-compatible and PVC
result storage tiers, do not exist on the Rust platform. [Distributed processing plan on the Rust
platform](#distributed-processing-plan-on-the-rust-platform) describes what the current platform does for
each phase of the plan.
:::

## Distributed processing plan on the Rust platform

Checked on 2026-12-27 against noetl/server v4.11.7 (`687e771e`), noetl/worker v7.1.1 (`a46e2fe8`),
noetl/tools v6.6.0 (`293bdd18`), and noetl/cli v9.27.0 (`beb1a9f5`). File paths below are in
noetl/server unless another repository is named. For details, see
[NoETL Distributed Runtime + Event-Sourced Shared Memory Spec](./noetl_distributed_runtime_spec.md),
[Distributed Fan-Out Mode Spec](./distributed_fanout_mode_spec.md),
[NoETL Async Sharded Architecture](./noetl_async_sharded_architecture.md),
[NoETL Data Plane Architecture](./noetl_data_plane_architecture.md), and
[Storage and Streaming Alignment with RisingWave](./noetl_storage_and_streaming_alignment.md).

The Rust platform keeps the plan's core ideas that routing decisions are made by the orchestrator
(`orchestrate-core`) and that PostgreSQL `noetl.event` is the authoritative execution event store, while
other invariants listed below changed, as the phase sections describe. Workers
do not coordinate workflow routing with each other, although workers claim commands through the EHDB
command-bus coordinator, which a worker process can host (noetl/worker `src/command_bus.rs`). The server plans and dispatches the `start` step itself
(`src/handlers/execute.rs`). For later triggers, by default (`NOETL_ORCHESTRATE_PLUGIN_DRIVE`, default
`true`), the server does not evaluate the orchestrator itself: it issues a `system/orchestrate` command
(`__orchestrate__`) to the system worker pool, and applies the commands and events that the worker
returns (`src/config/app.rs`, `src/handlers/events.rs`). With
`NOETL_ORCHESTRATE_PLUGIN_DRIVE=false`, the server evaluates the orchestrator in process.
It reaches those goals differently from the plan below. NATS is no longer the server's internal command or event transport or a
loop-state cache, the execution-state trigger is gone, and there is no separate fan-out profile, S3 or
PVC result tier, or partial-result streaming.

### Phase 0: correctness

- **Command dispatch (P0.1).** The DDL has no `uidx_event_command_issued_command_id` unique index
  (`db/ddl/postgres/schema_ddl.sql`). Instead, within one server process, a per-execution in-process
  lock serializes orchestration for one execution, so concurrent completion triggers for the same
  execution that reach that process do not advance its cached state at the same time, and an
  `orchestrate_in_flight` guard stops a second `system/orchestrate` drive from being issued while one
  is outstanding, until the guard expires after `IN_FLIGHT_STALE_AFTER` (40 seconds), after which a new
  drive may be issued (`src/handlers/events.rs`, `src/state.rs`). These are process-local guards; server
  replicas coordinate an execution only when execution affinity is active (see Sharding below). Each workflow step command's
  `command.issued` event records a string `meta.command_id` of
  `<execution_id>:<step>:<event_id>`, or `<execution_id>:<step>:<event_id>:i<index>` for a loop
  iteration; the `noetl.command` row itself gets a separate snowflake `command_id`
  (`src/handlers/execute.rs`). Claiming is guarded separately: `POST /api/commands/{event_id}/claim`
  takes `pg_try_advisory_xact_lock` on the command id and rejects a claim by a different worker when a
  `command.claimed` event already exists (`src/handlers/events.rs`).
- **Loop completion (P0.2).** The runtime does not emit `loop.done` events, and the DDL has no
  `uidx_event_loop_done_loop_id` index. A sequential or parallel loop step records
  `iterations_expected` on its `step.enter` and, if the loop is non-empty and no iteration has failed, completes once that many distinct iteration
  `command_id`s have completed; repeated completions of the same `command_id` are ignored
  (`orchestrate-core/src/state.rs`). When the completed loop step's `next` arcs are evaluated,
  `event.name` is `loop.done` (`orchestrate-core/src/orchestrator.rs`).
- **Loop state (P0.3).** There is no `loop.started` event and no NATS KV loop cache. Loop progress
  lives in the orchestrator's `WorkflowState`. In the default configuration (`NOETL_STATE_BUILDER=server`,
  `NOETL_STATE_BUILD_MODE=event_scan`), the server caches that state in memory per execution and
  rebuilds it from `noetl.event`, starting from the latest `noetl.projection_snapshot` row when one
  exists (`src/handlers/events.rs`, `src/services/orch_snapshot.rs`, `src/config/app.rs`). By default the server writes
  that snapshot itself, subject to a minimum interval of `SNAPSHOT_INTERVAL_EVENTS = 500` and other
  gate checks. A background reconcile poller periodically re-drives cached executions that stalled
  (`src/main.rs`). The loop collection is not copied to object storage; it is re-evaluated from
  `loop.in`.
- **Stale claims (P0.4).** The Rust worker sends no per-command `command.heartbeat` events; it sends
  pool heartbeats to `POST /api/worker/pool/heartbeat` every `WORKER_HEARTBEAT_INTERVAL` seconds
  (default 15), carrying only its name (noetl/worker `src/worker.rs`, `src/client/control_plane.rs`,
  `src/config.rs`). Nothing re-enqueues a stale claimed command. The orphan-command sweep, off by
  default (`NOETL_ORPHAN_SWEEP_ENABLED`), ends a running execution with `playbook.failed` when its
  latest outstanding `command.claimed` belongs to a worker with no `noetl.runtime` heartbeat within
  `orphan_worker_ttl_secs` (default 90) and the claim is older than `orphan_sweep_grace_secs`
  (default 180). It deliberately fails rather than re-queues, to avoid repeating side effects
  (`src/handlers/orphan_sweep.rs`, `src/config/app.rs`). The non-convergence sweep
  (`NOETL_NONCONVERGENCE_SWEEP_ENABLED`, default off) also ends stalled executions with
  `playbook.failed` (`src/handlers/nonconvergence_sweep.rs`).

### Phase 1: schema

- **Indexes (P1.1).** The DDL defines none of `idx_event_loop_id_type`,
  `uidx_event_loop_done_loop_id`, or `uidx_event_command_issued_command_id`
  (`db/ddl/postgres/schema_ddl.sql`). Loop counting happens in orchestrator state, not in SQL.
- **Execution-state trigger (P1.2).** As the warning in the original text notes, the schema drops
  `trg_event_to_execution` and `noetl.trg_execution_state_upsert()`
  (`db/ddl/postgres/schema_ddl.sql`). `noetl.execution.state` is not maintained with
  `loop` or `fanout` progress.
- **`result_ref.store_tier` (P1.3).** The check constraint allows `memory`, `kv`, `disk`,
  `object`, `s3`, `gcs`, `db`, `duckdb`, and `eventlog`, with no `pvc`
  (`db/ddl/postgres/schema_ddl.sql`). No Rust server code reads or writes `noetl.result_ref`.

### Phase 2: storage

- **Result externalization.** The worker keeps a scrubbed step result inline when its serialized context
  is within `NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES` (default 100 KiB); `__orchestrate__` drive
  results always stay inline. Larger results go to `PUT /api/result/{execution_id}`, and the event
  carries a `noetl://` reference when that upload succeeds (noetl/worker `src/executor/command.rs`,
  `src/handlers/result_store.rs`). If the upload fails, the worker falls back to a same-node
  shared-memory hint, or to a status-only result if that also fails. By default the handler also inserts a `noetl.result_store` row
  (`NOETL_RESULT_STORE_DUAL_WRITE`, default `true`; `src/config/app.rs`).
- **Object tier.** `PUT`/`GET /api/internal/objects/{*key}` is backed by
  `NOETL_OBJECT_STORE_BACKEND=postgres` (default, `noetl.object_store`) or `gcs`, which needs
  `NOETL_OBJECT_STORE_GCS_BUCKET` and otherwise falls back to Postgres with a warning
  (`src/services/object_backend.rs`). S3 is not a server object-store backend.
- **S3-compatible store and PVC tiers (P2.1–P2.3).** There is no S3-compatible or PVC result tier
  configured by `NOETL_S3_*`, `NOETL_DEFAULT_STORE_TIER`, or `NOETL_PVC_MOUNT_PATH`. For
  over-budget results the worker also makes a best-effort write to a same-node Arrow IPC shared-memory
  cache (noetl/worker `src/executor/command.rs`).

### Phase 3: distributed fan-out

There is no `loop_mode: fanout`. A step's `loop:` uses `loop.spec.mode`: `sequential`
(default) dispatches the next iteration when the previous one completes (unless a step or loop iteration has failed), `parallel` dispatches every
item at once, and `cursor` alternates claim commands with body commands. Each iteration is an
ordinary command. By default it is published to the execution's worker pool, where workers claim commands
as competing consumers, so parallel iterations can run on different workers (noetl/worker
`src/command_bus.rs`).
Each worker runs at most `WORKER_MAX_CONCURRENT` commands at once (default 4, noetl/worker
`src/config.rs`). `loop.spec.max_in_flight` is parsed but does not bound fan-out
(`orchestrate-core/src/parse.rs`).

In current noetl/server, a `mode: cursor` loop on the `start` step is planned before anything
is written and dispatches the frame-0 claim, and an empty sequential or parallel loop on `start`
writes `step.enter` and `step.exit` together (`src/handlers/execute.rs`).

The current runtime does not emit `loop.fanout.*`, `loop.shard.*`, or `loop.fanin.completed`
events, although the replay projection still recognizes `loop.shard.done`, `loop.shard.failed`,
`loop.done`, and `loop.fanin.completed` if they appear in a log (`src/services/replay.rs`). There
are no `fanin.*` variables and no per-shard retry (`fanout.max_shard_retries`). By default, a tool
that returns an error or timeout status still ends its command with `command.completed`, so the loop
counts that iteration as done; with `NOETL_EXECUTION_FAIL_ON_STEP_ERROR` set (off by default),
such a result becomes `command.failed`, unless an explicit `case` exited the step (noetl/worker `src/executor/command.rs`). A tool call that
fails outright in the worker, and a terminal pre-dispatch failure, are reported as `command.failed`; a
transient pre-dispatch failure with attempts remaining emits no terminal event (noetl/worker
`src/executor/command.rs`). Since noetl/server v4.11.8, a `command.failed`
event records a failed loop iteration. From the first failure, the orchestrator issues no new commands;
the loop step becomes failed once its issued iterations have settled, and the orchestrator ends the
execution with `playbook.failed` after outstanding work has drained
(`orchestrate-core/src/state.rs`, `orchestrate-core/src/orchestrator.rs`). See
[Distributed Fan-Out Mode Spec](./distributed_fanout_mode_spec.md) for loop modes, iteration commands,
and fan-in. See the same page for the server versions that introduced the `start`-loop behavior described above.

### Phase 4: communication

- **Event transport (P4.1).** Workers report events to the server over HTTP with `POST /api/events`.
  With `NOETL_WORKER_FUSE_LIFECYCLE` set (off by default), an eligible successful single-tool command
  sends its `call.done` and `command.completed` together in one `POST /api/events/seq` request
  (noetl/worker `src/client/control_plane.rs`, `src/executor/command.rs`; noetl/server `src/main.rs`). There is no
  `NOETL_EVENT_TRANSPORT` and no NATS worker-event stream. Commands travel on the EHDB command bus:
  the server requires `NOETL_COMMAND_BUS` and `NOETL_EVENT_BUS` with no default, accepts
  `ehdb` or transitional `shadow`, and rejects `nats` (`src/command_bus.rs`,
  `src/event_bus.rs`). A command-mode worker requires `NOETL_COMMAND_BUS=ehdb` and
  `NOETL_COMMAND_BUS_CLAIM_ADDR` (noetl/worker `src/worker.rs`). A worker takes a command from the EHDB coordinator, and the
  authoritative claim on the server stays on HTTP (`POST /api/commands/{event_id}/claim`).
- **Capacity and targeted dispatch (P4.2–P4.3).** The worker heartbeat sends only the worker name, so it
  reports no available slots. `noetl.runtime` has a `capacity` column
  (`db/ddl/postgres/schema_ddl.sql`), but there is no server-side routing based on advertised worker
  capacity and no per-worker command subject. Distribution is by competing consumers on the pool, and
  each worker claims another command only when it has a free `WORKER_MAX_CONCURRENT` slot
  (noetl/worker `src/worker.rs`).

### Phase 5: observability and streaming

- **Status API (P5.1).** `GET /api/executions/{execution_id}` and
  `GET /api/executions/{execution_id}/status` derive their answers from `noetl.event`, not from a
  projection row; the status endpoint also counts non-terminal `noetl.command` rows before it infers
  `COMPLETED` when there is no terminal event. The status response has `status`, `current_step`, `is_cancelled`, and a
  `progress` object with step counts, and no `loop_progress` (`src/services/execution.rs`).
  `noetl status` reads the status endpoint (noetl/cli `src/lib.rs`). With
  `NOETL_EXECUTION_WAIT` on, `GET /api/executions/{execution_id}/wait` long-polls the same status
  (`src/main.rs`, `src/handlers/executions.rs`).
- **Partial results (P5.2).** There is no `call.partial` event type in the server, worker, tools, or
  CLI. Incremental work uses `loop.spec.mode: cursor`, the `subscription` tool, or
  `WORKER_MODE=subscription` listeners instead.

### Sharding

The server maps an `execution_id` to one of 4,096 xxHash64 partitions and then to
`partition % NOETL_SHARD_COUNT` (`NOETL_SHARD_COUNT` defaults to 1). Server startup refuses a
`NOETL_SHARD_COUNT` that does not divide 4,096 (`src/sharding.rs`), and current noetl/worker
also refuses such a count at startup (noetl/worker `src/main.rs`,
`src/sharding.rs`). Server execution affinity is opt-in (`NOETL_EXECUTION_AFFINITY`) and active
only with `NOETL_SHARD_COUNT > 1` and `NOETL_PEER_URL_TEMPLATE` (`src/state.rs`). On the
worker, `AffinityConfig` is runtime-inert, and `NOETL_SHARD_INDEX`/`NOETL_SHARD_COUNT` apply
to worker EHDB event-log shard ownership only when `NOETL_EHDB_EVENTLOG_BACKEND=durable_segment` is
selected (default `local_reference`; noetl/worker `src/ehdb/eventlog_backend.rs`). The worker
embeds `ehdb-reference` v0.15.1 (noetl/worker `Cargo.toml`). All iteration commands of one
execution belong to that execution, so sharding does not split a loop across shards.


## Python-era distributed processing plan

Every section from here to the end of the page is the original enhancement plan, written for the
Python-era platform, which was removed in noetl/noetl `25bef859` (2026-08-30).

# NoETL Distributed Processing Enhancement Plan

:::warning[Partially superseded]
Phase 1 ("Schema Enhancements") — specifically P1.2 ("`noetl.execution.state` loop progress via trigger") — is **superseded by [noetl_async_sharded_architecture.md](./noetl_async_sharded_architecture.md)**. The `trg_execution_state_upsert` trigger is removed; an async `ProjectionWorker` computes `execution.state` per shard. The unique indexes from P1.1 (`uidx_event_command_issued_command_id`, `uidx_event_loop_done_loop_id`, `idx_event_loop_id_type`) remain authoritative. Phase 0, Phase 2 (storage), Phase 3 (fan-out), Phase 4 (NATS transport), and Phase 5 (observability) remain authoritative; see the async/sharded doc for how they interact with the new projection and shard model.
:::

## Context and Motivation

This plan addresses a set of confirmed bugs and architectural gaps in NoETL's distributed server-worker execution model discovered during the `test_pft_flow` regression (10 facilities × 1000 patients × 5 data types). The workload exposed:

1. **Premature `loop.done` emission** — the race between concurrent `call.done` events causes the server to fire `loop.done` before all iterations have saved their results, silently dropping patients.
2. **Over-dispatch** — duplicate `command.issued` events generated by concurrent `handle_event()` coroutines cause the same step to execute more times than intended.
3. **Loop state loss** — NATS KV is not a durable store; server restart or NATS outage loses loop progress and prevents recovery.
4. **Stale claim reclaim is in the wrong layer** — playbooks embed `FOR UPDATE ... WHERE claimed_at < NOW() - INTERVAL '5 minutes'` SQL as a workaround for missing orchestration-level claim expiry.
5. **No distributed fan-out** — large parallel workloads (10⁵+ items) are limited to `max_in_flight` within a single loop on a single server coroutine; true cross-worker shard distribution is specced but not implemented.
6. **HTTP event emission overhead** — every worker result requires a new HTTP connection to the server; high-frequency events (heartbeats, shard completions) add unnecessary latency.

The `noetl.execution` table is a **projection table** — it maintains a live snapshot of each playbook execution instance and is updated by a PostgreSQL trigger on every `noetl.event` INSERT. The same projection pattern is used for loop progress tracking.

All phases below are independently deliverable. Phases 0 and 1 are prerequisites for all later phases.

---

## Architecture Invariants (must not be violated by any phase)

- **Server is the sole routing authority.** Workers never synthesize routing decisions. Workers emit events; the server evaluates `next.arcs[].when` conditions and issues commands.
- **Event table is the authoritative source of truth.** NATS KV and in-memory state are caches. Any state that must survive server restart must be in `noetl.event` or a projection table.
- **Workers do not communicate with each other directly.** All coordination flows through the server (via NATS subject or HTTP API).
- **Command dispatch is idempotent.** A `command.issued` event for a given `(execution_id, command_id)` must exist at most once. The unique index enforces this at the DB level.
- **Loop collection is never stored in volatile memory as the only copy.** Large collections go to object storage (GCS/S3-compatible); a reference is stored in the `loop.started` event.

---

## Phase 0: Correctness Fixes

**Goal:** Eliminate the confirmed race conditions causing patient data loss and over-dispatch. These bugs block all meaningful regression testing of later phases.

### P0.1 — Atomic `command.issued` deduplication

**Problem:** Two concurrent `handle_event()` coroutines both pass the read-check-write deduplication guard and both insert `command.issued` events for the same `(execution_id, step, attempt)`, causing double dispatch.

**Fix:** Add a unique partial index on `noetl.event`:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS uidx_event_command_issued_command_id
    ON noetl.event (execution_id, (meta->>'command_id'))
    WHERE event_type = 'command.issued' AND meta ? 'command_id';
```

In `handle_event()` (server-side `events.py`), replace the read-check-write pattern with try/catch on the INSERT:

```python
try:
    await db.execute("INSERT INTO noetl.event ... VALUES (...)")
    # succeeded → sole issuer → publish to NATS
    await nats.publish(command_notification)
except UniqueViolationError:
    logger.info("[DEDUP] command.issued already exists for command_id=%s — skipping", command_id)
    return []
```

**Acceptance criteria:**
- [ ] Unique index exists in schema DDL and applied to all partitions.
- [ ] `handle_event()` catches `UniqueViolationError` on `command.issued` INSERT and returns `[]` without publishing to NATS.
- [ ] Unit test: two concurrent coroutines processing the same `call.done` event → exactly one `command.issued` row in DB, exactly one NATS publish.
- [ ] `tooling_non_blocking` fixture: each core tool step shows `issued_count == 5`, `terminal_count == 5` after full run.
- [ ] `test_pft_flow` regression: no over-dispatch observed on any data-type batch loop.

### P0.2 — Atomic `loop.done` emission

**Problem:** The server computes `new_count >= collection_size` to decide whether to fire `loop.done`. Two concurrent coroutines both read `new_count = N-1`, both increment to `N = collection_size`, and both attempt to claim `loop.done` via NATS KV `try_claim_loop_done`. Under NATS KV failure or race, neither or both fire `loop.done`, terminating the batch loop prematurely.

**Fix:** Replace the NATS KV `try_claim_loop_done` claim with an event-table-based atomic claim:

```sql
-- Insert loop.done event atomically; only the first succeeds
INSERT INTO noetl.event (execution_id, event_id, event_type, node_name, meta, catalog_id, created_at)
VALUES ($1, $2, 'loop.done', $step, $meta::jsonb, $catalog_id, NOW())
ON CONFLICT (execution_id, (meta->>'loop_id'), event_type)  -- needs partial unique index
DO NOTHING
RETURNING event_id;
-- Only the coroutine that gets a RETURNING row proceeds to generate next routing commands.
```

Add partial unique index:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS uidx_event_loop_done_loop_id
    ON noetl.event (execution_id, (meta->>'loop_id'))
    WHERE event_type = 'loop.done' AND meta ? 'loop_id';
```

**Acceptance criteria:**
- [ ] Unique index for `loop.done` per `(execution_id, loop_id)` exists.
- [ ] `events.py` loop-done path: only one coroutine per `loop_id` generates routing commands; all others detect `DO NOTHING` and return empty.
- [ ] Unit test: 20 concurrent `call.done` events for a 20-item loop → exactly one `loop.done` event in DB, exactly one next-step `command.issued`.
- [ ] `test_pft_flow` regression: `validate_facility_results` shows 1000/1000 for assessments (not ~100 as under the race bug). `assessments_done == assessments_queue_done` for all facilities.

### P0.3 — Loop state persistence: event table as authority

**Problem:** Loop collection and counters live in NATS KV. On server restart or NATS outage, loop progress is lost and recovery emits duplicate commands or misses `loop.done`.

**Fix:** Write a `loop.started` event at loop initialization time carrying the collection reference and size. Counters are derived from event table counts rather than NATS KV counters. NATS KV remains a write-through cache for hot-path reads.

New event types to introduce (see schema doc for full field specification):

| `event_type` | Trigger | Key `meta` fields | `context` fields |
|---|---|---|---|
| `loop.started` | Server, on first loop command | `loop_id`, `collection_size` | `collection_ref` (GCS/S3-compatible URI) |
| `loop.item` | Server, per iteration | `loop_id`, `iter_index` | — |
| `loop.done` | Server, atomic | `loop_id`, `collection_size` | — |

Recovery on server startup or NATS KV miss:

```python
async def recover_loop_state_from_events(execution_id, step_name, loop_id, db):
    return await db.fetchrow("""
        SELECT
            COALESCE(MAX(current_index), -1)                                AS current_index,
            COUNT(*) FILTER (WHERE event_type = 'command.completed')        AS done_count,
            COUNT(*) FILTER (WHERE event_type = 'command.failed')           AS failed_count,
            MAX(CASE WHEN event_type = 'loop.started'
                     THEN context->>'collection_ref' END)                    AS collection_ref,
            MAX(CASE WHEN event_type = 'loop.started'
                     THEN (meta->>'collection_size')::int END)               AS collection_size
        FROM noetl.event
        WHERE execution_id = $1
          AND node_name    = $2
          AND meta->>'loop_id' = $3
    """, execution_id, step_name, loop_id)
```

**Acceptance criteria:**
- [ ] `loop.started` event written to `noetl.event` whenever a loop is initialized.
- [ ] `loop.started` event `context->>'collection_ref'` points to a valid object storage URI when collection size > configurable threshold (default 1000 items).
- [ ] Server startup auto-resume rebuilds loop state from event table for all `RUNNING` executions with active loops (does not require NATS KV).
- [ ] Integration test: kill server mid-loop (50% complete), restart, verify loop resumes from correct index without re-processing already-done iterations.
- [ ] NATS KV remains a cache; its absence does not cause data loss or incorrect `loop.done`.

### P0.4 — Orchestration-level claim expiry (reaper enhancement)

**Problem:** When a worker crashes mid loop-iteration, the `command.heartbeat` stops. The work-queue row stays `claimed` indefinitely. Playbooks work around this by embedding `WHERE claimed_at < NOW() - INTERVAL '5 minutes'` SQL, coupling business logic to infrastructure recovery.

**Fix:** Extend the server reaper to detect commands with no heartbeat beyond `NOETL_COMMAND_HEARTBEAT_TIMEOUT_SECONDS` (default: 300s) and re-enqueue them:

```python
# In reaper / recovery.py:
stale_commands = await db.fetch("""
    SELECT e.execution_id, e.meta->>'command_id' AS command_id, e.node_name, e.event_id
    FROM noetl.event e
    WHERE e.event_type = 'command.claimed'
      AND NOT EXISTS (
          SELECT 1 FROM noetl.event h
          WHERE h.execution_id = e.execution_id
            AND h.meta->>'command_id' = e.meta->>'command_id'
            AND h.event_type IN ('command.completed', 'command.failed', 'command.heartbeat')
            AND h.created_at > NOW() - INTERVAL '{timeout}s'
      )
      AND e.created_at < NOW() - INTERVAL '{timeout}s'
""", timeout=heartbeat_timeout)
# Re-enqueue each stale command via NATS
```

**Acceptance criteria:**
- [ ] Reaper detects `command.claimed` events with no heartbeat within the timeout window.
- [ ] Re-enqueued commands respect `max_attempts`; exhausted commands emit `command.failed`.
- [ ] Workers receiving re-enqueued commands use the advisory lock (`pg_try_advisory_xact_lock`) on `command_id` to avoid double execution if the original worker recovers.
- [ ] Integration test: suspend a worker mid-loop-iteration for > timeout, verify the reaper re-enqueues and a different worker completes the iteration.
- [ ] `test_pft_flow`: remove the `reclaim_stale` CTE from all `load_patients_for_*` steps after this is validated.

---

## Phase 1: Schema Enhancements

**Goal:** Extend `noetl.event`, add projection tables, and update `noetl.execution` trigger to support loop progress tracking, fan-in tracking, and the new `pvc`/`object-store` storage tier — all without breaking existing event consumers.

See companion document `noetl_schema_enhancements.md` for full DDL.

### P1.1 — New loop event types and indexes

Add indexes supporting loop progress queries and fan-in counting:

```sql
-- Fast fan-in counting: COUNT(*) WHERE execution_id=$1 AND meta->>'loop_id'=$2 AND event_type IN (...)
CREATE INDEX IF NOT EXISTS idx_event_loop_id_type
    ON noetl.event (execution_id, (meta->>'loop_id'), event_type)
    WHERE meta ? 'loop_id';

-- Atomic loop.done claim (see P0.2)
CREATE UNIQUE INDEX IF NOT EXISTS uidx_event_loop_done_loop_id
    ON noetl.event (execution_id, (meta->>'loop_id'))
    WHERE event_type = 'loop.done' AND meta ? 'loop_id';

-- Atomic command.issued dedup (see P0.1)
CREATE UNIQUE INDEX IF NOT EXISTS uidx_event_command_issued_command_id
    ON noetl.event (execution_id, (meta->>'command_id'))
    WHERE event_type = 'command.issued' AND meta ? 'command_id';
```

**Acceptance criteria:**
- [ ] All three indexes created idempotently in `schema_ddl.sql` and applied to all existing partitions.
- [ ] `EXPLAIN` on fan-in count query shows index scan on `idx_event_loop_id_type`.
- [ ] Existing event writer code produces no new constraint violations on normal (non-duplicate) workloads.

### P1.2 — `noetl.execution.state` loop progress via trigger

Extend `trg_execution_state_upsert` to maintain `execution.state->'loop'` JSON for each active loop step. The `noetl.execution` table is a **projection table** — it must always be reconstructable from `noetl.event`.

`execution.state` schema:

```json
{
  "loop": {
    "{step_name}": {
      "loop_id": "...",
      "total": 1000,
      "done": 456,
      "failed": 2,
      "collection_ref": "s3://noetl-bucket/exec/.../loop/step_name/collection.json",
      "completed": false
    }
  },
  "fanout": {
    "{step_name}": {
      "loop_id": "...",
      "total_shards": 20,
      "done": 15,
      "failed": 1,
      "status": "running"
    }
  }
}
```

Trigger handles: `loop.started`, `loop.item`, `loop.done`, `loop.fanout.started`, `loop.shard.done`, `loop.shard.failed`, `loop.fanin.completed`.

**Acceptance criteria:**
- [ ] Trigger updated in `schema_ddl.sql`; existing trigger dropped and recreated.
- [ ] After `loop.started` event: `execution.state->'loop'->'step_name'->>'total'` matches `meta->>'collection_size'`.
- [ ] After each `call.done` within loop: `execution.state->'loop'->'step_name'->>'done'` increments correctly.
- [ ] After `loop.done`: `execution.state->'loop'->'step_name'->>'completed'` = `true`.
- [ ] `GET /api/executions/{id}` can return loop progress from `execution.state` without scanning event table.
- [ ] Reconstruction test: delete `noetl.execution` row for a completed execution, replay its events through the trigger, verify `state` matches expected.

### P1.3 — `result_ref.store_tier` extension for object storage/PVC

```sql
ALTER TABLE noetl.result_ref
    DROP CONSTRAINT IF EXISTS result_ref_store_tier_check;

ALTER TABLE noetl.result_ref
    ADD CONSTRAINT result_ref_store_tier_check
    CHECK (store_tier IN (
        'memory', 'kv', 'object', 's3', 'gcs', 'db', 'duckdb', 'eventlog', 'pvc'
    ));
```

- `s3`: S3-compatible object-store endpoint; `physical_uri` = `s3://bucket/key` with endpoint configured via env.
- `pvc`: Kubernetes PVC or FUSE-mounted volume; `physical_uri` = absolute local path (e.g., `/data/exec/{eid}/step/name.parquet`).

**Acceptance criteria:**
- [ ] Constraint updated; existing rows unaffected.
- [ ] `StoreTier` Python enum updated with `S3 = "s3"` and `PVC = "pvc"`.
- [ ] `result_store.py` dispatches `StoreTier.S3` to an S3-compatible client.
- [ ] `result_store.py` dispatches `StoreTier.PVC` to local filesystem read/write.

---

## Phase 2: Storage Layer — S3-compatible object store and PVC

**Goal:** Add S3-compatible object store as an S3-compatible local storage backend for kind/local Kubernetes deployments, eliminating the need for GCS/S3 credentials in development. Add PVC/FUSE-mounted volume support for large file exchange between workers.

### P2.1 — S3-compatible object store Kubernetes deployment for local kind

Deploy S3-compatible object store in the kind cluster as part of the NoETL stack:

```yaml
# ops/helm/noetl/templates/object-store.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: noetl-object-store
  namespace: noetl
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: object-store
          image: object-store/object-store:latest
          args: ["server", "/data", "--console-address", ":9001"]
          env:
            - name: OBJECT_STORE_ACCESS_KEY
              value: noetl
            - name: OBJECT_STORE_SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: noetl-object-store-secret
                  key: password
          volumeMounts:
            - name: object-store-data
              mountPath: /data
      volumes:
        - name: object-store-data
          persistentVolumeClaim:
            claimName: noetl-object-store-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: noetl-object-store-pvc
  namespace: noetl
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 20Gi
---
apiVersion: v1
kind: Service
metadata:
  name: noetl-object-store
  namespace: noetl
spec:
  ports:
    - name: api
      port: 9000
    - name: console
      port: 9001
  selector:
    app: noetl-object-store
```

Worker/server environment variables for S3-compatible object store:

```bash
NOETL_S3_ENDPOINT=http://noetl-object-store.noetl.svc.cluster.local:9000
NOETL_S3_ACCESS_KEY=noetl
NOETL_S3_SECRET_KEY=<secret>
NOETL_S3_BUCKET=noetl-results
NOETL_S3_REGION=us-east-1          # S3-compatible object store ignores this but boto3 requires it
NOETL_DEFAULT_STORE_TIER=s3         # Override default from gcs/generic object for kind
```

**Acceptance criteria:**
- [ ] `noetl` Helm chart includes optional S3-compatible object store deployment controlled by `object-store.enabled: true`.
- [ ] S3-compatible object store deploys successfully on local kind cluster.
- [ ] S3-compatible object store bucket `noetl-results` created automatically at startup (via init container or SDK).
- [ ] `noetl run` playbooks in kind cluster successfully externalize results to S3-compatible object store when `NOETL_DEFAULT_STORE_TIER=object-store`.
- [ ] S3-compatible object store console accessible via `kubectl port-forward svc/noetl-object-store 9001:9001`.

### P2.2 — S3-compatible object store backend in `result_store.py`

```python
elif store == StoreTier.S3:
    endpoint = os.getenv("NOETL_S3_ENDPOINT")
    bucket   = os.getenv("NOETL_S3_BUCKET", "noetl-results")
    key      = f"exec/{temp_ref.execution_id}/{temp_ref.source_step}/{temp_ref.name}"
    client   = _get_s3_client(endpoint_url=endpoint)  # cached boto3 client
    await asyncio.to_thread(
        client.put_object, Bucket=bucket, Key=key, Body=data_bytes
    )
    temp_ref.physical_uri = f"s3://{bucket}/{key}"
    temp_ref.store = StoreTier.S3
    return temp_ref.ref
```

Resolve:
```python
elif store == StoreTier.S3:
    bucket, key = _parse_s3_uri(ref.physical_uri)
    response = await asyncio.to_thread(
        _get_s3_client().get_object, Bucket=bucket, Key=key
    )
    return json.loads(response["Body"].read())
```

**Acceptance criteria:**
- [ ] `StoreTier.S3` store/resolve round-trip works for JSON and binary payloads.
- [ ] Fallback chain: `S3 → KV → OBJECT` when S3-compatible object store is unavailable.
- [ ] Unit test with S3-compatible object store testcontainer or mock: store 15MB dataset, resolve, verify content.
- [ ] DuckDB tool can read Parquet from S3-compatible object store via `s3_url` with S3-compatible object store endpoint override.

### P2.3 — PVC/FUSE-mounted volume store tier

For kind (ReadWriteMany NFS or hostPath):

```yaml
# Add shared data volume to worker and server pods
volumes:
  - name: noetl-shared-data
    persistentVolumeClaim:
      claimName: noetl-shared-data-pvc   # ReadWriteMany for multi-worker
containers:
  - name: noetl-worker
    volumeMounts:
      - name: noetl-shared-data
        mountPath: /data
    env:
      - name: NOETL_PVC_MOUNT_PATH
        value: /data
```

For GCP (gcsfuse-csi driver):

```yaml
volumes:
  - name: noetl-gcs-fuse
    csi:
      driver: gcsfuse.csi.storage.gke.io
      volumeAttributes:
        bucketName: noetl-demo-data
        mountOptions: "implicit-dirs,file-cache:max-size-mb:2048"
```

`result_store.py` PVC tier:

```python
elif store == StoreTier.PVC:
    mount_root = os.getenv("NOETL_PVC_MOUNT_PATH", "/data")
    path = f"{mount_root}/exec/{temp_ref.execution_id}/{temp_ref.source_step}/{temp_ref.name}"
    os.makedirs(os.path.dirname(path), exist_ok=True)
    async with aiofiles.open(path, "wb") as f:
        await f.write(data_bytes)
    temp_ref.physical_uri = path
    return temp_ref.ref
```

DuckDB steps access PVC-stored Parquet directly:

```yaml
- name: analyze
  kind: duckdb
  spec:
    query: |
      SELECT COUNT(*) FROM read_parquet('{{ input.data_path }}')
```

**Acceptance criteria:**
- [ ] `StoreTier.PVC` store/resolve works for files up to 1GB.
- [ ] Two workers in the same kind cluster can read a PVC file written by a third worker.
- [ ] DuckDB tool accepts `physical_uri` from a `result_ref` with `store_tier='pvc'` and reads without downloading.
- [ ] Integration test: step A writes 500MB Parquet to PVC, step B reads with DuckDB, asserts row count.
- [ ] Tier selection: files > `NOETL_PVC_TIER_THRESHOLD_BYTES` (default 10MB) route to PVC when `NOETL_PVC_MOUNT_PATH` is set.

---

## Phase 3: Distributed Fan-out

**Goal:** Implement the `loop_mode: fanout` execution profile specified in `distributed_fanout_mode_spec.md`. Each loop iteration becomes an independent command dispatched to any available worker, with server-managed fan-in tracking using the event table.

### P3.1 — Fan-out server-side command generation

When a step has `spec.loop_mode: fanout`, the server's `handle_event()` on the step entry event:

1. Evaluates `loop.in` to get the collection.
2. Stores collection in S3-compatible object store/GCS/PVC via `result_ref` and writes a `loop.fanout.started` event with `meta = {loop_id, total_shards: N}`.
3. Generates N independent `command.issued` events, each carrying `meta = {loop_id, shard_id, iter_index, iter_key}` and a single-item `input` (the iteration element or a reference to it).
4. Publishes N NATS notifications.

No single worker is responsible for the loop; the server splits it before dispatch.

New event types:

| `event_type` | Author | `meta` fields | Notes |
|---|---|---|---|
| `loop.fanout.started` | Server | `loop_id`, `total_shards` | Written once per fan-out activation |
| `loop.shard.enqueued` | Server | `loop_id`, `shard_id`, `iter_index`, `iter_key` | One per shard |
| `loop.shard.done` | Worker | `loop_id`, `shard_id`, `command_id` | Replaces `command.completed` for shard commands |
| `loop.shard.failed` | Worker | `loop_id`, `shard_id`, `command_id`, `error` | Replaces `command.failed` for shard commands |
| `loop.fanin.completed` | Server | `loop_id` | When done+failed == total_shards |

**Acceptance criteria:**
- [ ] `spec.loop_mode: fanout` in a step spec activates fan-out path.
- [ ] `loop.fanout.started` event written with correct `total_shards`.
- [ ] N `command.issued` events generated, each with unique `shard_id` and `iter_index`.
- [ ] Unit test: 100-item fan-out → 100 `command.issued` rows in DB, 100 NATS publishes.
- [ ] All 100 commands carry distinct `(loop_id, shard_id, iter_index)` tuples.

### P3.2 — Fan-in tracking and completion detection

On each `loop.shard.done` or `loop.shard.failed` event, the server queries:

```sql
SELECT
    (meta->>'total_shards')::int                                             AS total_shards,
    COUNT(*) FILTER (WHERE event_type = 'loop.shard.done')                  AS done,
    COUNT(*) FILTER (WHERE event_type = 'loop.shard.failed')                AS failed
FROM noetl.event
WHERE execution_id = $1
  AND node_name    = $2
  AND meta->>'loop_id' = $3
  AND event_type IN ('loop.fanout.started', 'loop.shard.done', 'loop.shard.failed')
GROUP BY 1;
```

When `done + failed = total_shards`, emit `loop.fanin.completed` (atomic via unique index on `(execution_id, meta->>'loop_id') WHERE event_type='loop.fanin.completed'`) and evaluate the parent step's `next.arcs`.

`fanin.*` variables available in `next.arcs[].when` expressions:

```yaml
next:
  arcs:
    - step: aggregate_results
      when: '{{ fanin.status == "complete" }}'
    - step: handle_partial
      when: '{{ fanin.status == "partial" }}'
```

**Acceptance criteria:**
- [ ] Fan-in count query uses `idx_event_loop_id_type` index (verify with `EXPLAIN`).
- [ ] `loop.fanin.completed` emitted exactly once per `loop_id` (unique index enforced).
- [ ] `fanin.status`, `fanin.done`, `fanin.failed`, `fanin.total` available in `when` expressions after fan-in.
- [ ] `execution.state->'fanout'->'step_name'` updated by trigger on each shard event.
- [ ] Integration test: 50-shard fan-out where 48 succeed and 2 fail, `fanin.status = "partial"`, routing to correct arc.

### P3.3 — Shard-level retry

Failed shards are retried as independent commands (not full loop restart):

```python
# In handle_event() on loop.shard.failed:
if shard_attempts < max_shard_retries:
    retry_command = Command(
        execution_id=execution_id,
        step=step,
        tool=original_tool,
        input=original_shard_input,
        meta={
            "loop_id": loop_id,
            "shard_id": shard_id,
            "iter_index": iter_index,
            "iter_key": iter_key,
            "shard_attempt": shard_attempts + 1,
        }
    )
    await issue_command(retry_command)
else:
    # Count as failed, check fan-in completion
```

**Acceptance criteria:**
- [ ] `spec.fanout.max_shard_retries` configurable per step (default 2).
- [ ] Retry uses same `(loop_id, shard_id, iter_key)` for idempotency.
- [ ] Retry command goes through standard `command.issued` unique index (prevents duplicate retries).
- [ ] Integration test: 10-shard fan-out where 3 fail on attempt 1, succeed on attempt 2 → `fanin.status = "complete"`.

---

## Phase 4: Communication Architecture

**Goal:** Reduce HTTP overhead for high-frequency worker→server event emission by routing events through NATS JetStream. Keep HTTP for synchronous operations that require a response. No worker-to-worker direct communication.

See companion document `noetl_worker_communication.md` for the full analysis and rationale.

### P4.1 — NATS bidirectional event transport

Add a NATS JetStream consumer on the server for worker-emitted events:

```
NATS subject: noetl.events.{execution_id}
Stream:       NOETL_WORKER_EVENTS
Retention:    WorkQueuePolicy (consumed once by server)
Workers publish:
  - command.completed
  - command.failed
  - command.heartbeat
  - loop.shard.done
  - loop.shard.failed
Server subscribes via push consumer with ack.
```

Workers detect transport mode from environment:

```bash
NOETL_EVENT_TRANSPORT=nats          # nats | http (default: http for backwards compat)
NOETL_EVENT_NATS_SUBJECT_PREFIX=noetl.events
```

Operations that remain on HTTP (require synchronous response):

- `command.claimed` — synchronous advisory lock result needed
- Management: registration, health, status
- Command context fetch: `GET /api/commands/{event_id}`

**Acceptance criteria:**
- [ ] Workers with `NOETL_EVENT_TRANSPORT=nats` publish `command.completed/failed/heartbeat` to NATS.
- [ ] Server NATS consumer processes these events with the same `handle_event()` pipeline as HTTP path.
- [ ] NATS-emitted events are persisted to `noetl.event` table identically to HTTP-emitted events.
- [ ] `command.claimed` remains HTTP.
- [ ] Backwards compatibility: `NOETL_EVENT_TRANSPORT=http` uses existing path unchanged.
- [ ] Load test: 1000 concurrent loop iterations, NATS transport, p99 latency for event ingestion < 50ms.
- [ ] `test_pft_flow` passes end-to-end with `NOETL_EVENT_TRANSPORT=nats`.

### P4.2 — Worker capacity registry via heartbeat

Workers include available capacity in their heartbeat payload:

```python
# In worker heartbeat (every 15s):
await emit_event(Event(
    name="worker.capacity",
    payload={
        "worker_id": self.worker_id,
        "available_slots": self.max_concurrent - len(self.active_tasks),
        "active_tasks": len(self.active_tasks),
        "tool_pools": {
            "postgres": pg_pool.available,
            "duckdb": duckdb_available,
        }
    }
))
```

Server maintains in-memory capacity registry (not persisted; rebuilt from heartbeats):

```python
worker_capacity: dict[str, WorkerCapacity] = {}
# Updated on each worker.capacity event
```

**Acceptance criteria:**
- [ ] `runtime` table `capacity` column updated from heartbeat payload.
- [ ] Server in-memory capacity registry populated within 15s of worker startup.
- [ ] `GET /api/workers` returns current capacity per worker.
- [ ] No breaking change to existing workers without capacity payload.

### P4.3 — Capacity-aware NATS dispatch (targeted subjects)

When capacity registry is populated, server publishes to worker-specific NATS subject instead of broadcast:

```
Broadcast:  noetl.commands            (current, all workers)
Targeted:   noetl.commands.{worker_id} (new, specific worker)
```

Worker subscribes to both subjects; targeted messages take priority.

**Acceptance criteria:**
- [ ] Server selects worker with `available_slots > 0` for tool kind required.
- [ ] Broadcast subject retained as fallback when no targeted worker available.
- [ ] Integration test: 3 workers with different capacities → commands route to workers with capacity.
- [ ] No message loss when targeted worker goes offline before receiving (redelivery via broadcast).

---

## Phase 5: Observability and Streaming

**Goal:** Expose live execution progress from projection tables, add partial/streaming result support for large tool outputs.

### P5.1 — Execution status API from projection

`GET /api/executions/{id}` reads from `noetl.execution` (projection) without scanning `noetl.event`:

```python
# In execution.py API handler:
row = await db.fetchrow("""
    SELECT execution_id, status, last_event_type, last_node_name,
           start_time, end_time, state, error
    FROM noetl.execution
    WHERE execution_id = $1
""", execution_id)
```

Loop progress available as `state.loop.{step_name}` without additional queries.

**Acceptance criteria:**
- [ ] `GET /api/executions/{id}` response includes `loop_progress` field derived from `execution.state`.
- [ ] Response time < 10ms for any execution (single-row lookup, no event scan).
- [ ] `noetl status --json` CLI uses this endpoint; output includes per-step loop counts.
- [ ] Reconstruction: truncate `noetl.execution`, replay all events, verify state matches.

### P5.2 — Partial result streaming (`call.partial` event type)

Workers emitting large sequential results (postgres cursor, DuckDB scan) emit `call.partial` events per chunk before the final `call.done`:

```python
async for chunk in postgres_cursor.fetchmany(chunk_size):
    await emit_event(Event(
        name="call.partial",
        payload={
            "chunk_index": chunk_idx,
            "rows": chunk,
            "has_more": True,
        },
        meta={"command_id": command_id}
    ))
    chunk_idx += 1

await emit_event(Event(name="call.done", ...))
```

DSL: steps can react to `call.partial` via arc condition `on: call.partial`.

**Acceptance criteria:**
- [ ] `call.partial` events stored in `noetl.event` with `meta->>'chunk_index'`.
- [ ] Next step wired with `on: call.partial` receives each chunk as it arrives.
- [ ] `call.done` still required as terminal event; `call.partial` without `call.done` does not route.
- [ ] Integration test: postgres step streaming 10,000 rows in 10 chunks → downstream step processes each chunk independently.
- [ ] Memory bound: worker heap does not exceed 2× chunk size regardless of total dataset size.

---

## Test Fixture Requirements per Phase

| Phase | New/Modified Fixtures | Pass Criterion |
|---|---|---|
| P0 | `test_pft_flow` (existing) | 1000/1000 per facility, all 5 types |
| P0 | `tooling_non_blocking` (existing) | `issued == terminal == 5` per tool |
| P0.3 | New: `loop_state_recovery` | Loop resumes after server kill at 50% |
| P1 | `test_pft_flow` with state query | `execution.state.loop` matches actual counts |
| P2 | New: `object_store_large_result` | 500MB round-trip store/resolve in kind |
| P2 | New: `pvc_worker_exchange` | Worker A writes Parquet, Worker B reads DuckDB |
| P3 | New: `fanout_basic` (100 shards) | All 100 shards complete, fan-in fires once |
| P3 | New: `fanout_partial_failure` | 2/10 shards fail, `fanin.status=partial` |
| P4 | `test_pft_flow` with NATS transport | Same pass criterion as P0 |
| P5 | New: `streaming_chunks` | 10K rows, 10 chunks, downstream asserts each |

---

## Dependency Graph

```
P0.1 (dedup)  ──┐
P0.2 (loop.done)─┤──→ P1.1 (indexes) ──→ P1.2 (trigger) ──→ P5.1 (status API)
P0.3 (loop state)┘                                        ──→ P3.1 (fan-out)
                                                                    │
P0.4 (reaper)                                                       ├──→ P3.2 (fan-in)
                                                                    └──→ P3.3 (retry)
P1.3 (store_tier) ──→ P2.1 (S3-compatible object store k8s) ──→ P2.2 (backend)
                  ──→ P2.3 (PVC)

P4.1 (NATS transport) ──→ P4.2 (capacity) ──→ P4.3 (targeted dispatch)

P5.2 (call.partial) — independent
```

---

## File References

| Document | Location |
|---|---|
| This plan | `docs/features/noetl_distributed_processing_plan.md` |
| Schema DDL details | `docs/features/noetl_schema_enhancements.md` |
| Worker communication analysis | `docs/features/noetl_worker_communication.md` |
| Distributed fan-out spec | `docs/features/distributed_fanout_mode_spec.md` |
| Rust worker pool | `docs/features/worker-pool-rust.md` |
| DSL assignment/reference spec | `docs/features/noetl_dsl_assignment_and_reference_spec.md` |
| DSL refactoring spec | `docs/features/noetl_dsl_refactoring_spec.md` |
