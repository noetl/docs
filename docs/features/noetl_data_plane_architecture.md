---
sidebar_position: 45
title: NoETL Data Plane Architecture
description: Reference architecture for the data/control plane separation in NoETL — how result data flows through persistent storage instead of event context.
---

# NoETL Data Plane Architecture

:::caution[Python-era architecture record]
The sections from [Python-era data plane architecture](#python-era-data-plane-architecture) to the end of the
page describe the Python-era FastAPI control plane, Python `TempStore` (`temp_ref`), NATS K/V loop-collection
cache, and dual connection pools. The Python platform was removed in noetl/noetl `25bef859` (2026-08-30).
[Data plane architecture on the Rust platform](#data-plane-architecture-on-the-rust-platform) describes how
the current Rust server, worker, and tools handle result storage, externalization, reference resolution,
and connection pooling.
:::

## Data plane architecture on the Rust platform

Checked on 2026-12-22 against noetl/server v4.11.3 (`5379ba34`), noetl/worker `main` (`e0d2ede6`, post-v7.1.0), and noetl/tools v6.6.0 (`293bdd18`). File paths below are in noetl/server unless another repository is named.

The Rust platform still separates control-plane events from large result payloads, but externalization is uniform in the worker (`build_call_done_result`), durable storage is server-mediated (`noetl.result_store` and an optional Feather/JSON object tier), server-side NATS K/V for loop and execution state was removed (the worker's optional `noetl_subscription_circuit` bucket under `spool.backend: nats_object` is the only remaining live platform NATS K/V write path), and Postgres pooling is a single shared `sqlx` pool by default.

| Python-era design below | Rust platform |
|---|---|
| Control plane: FastAPI server with `ProjectionWorker`, 1-second `Checkpointer`, `ShardManager`, and `Reaper` | Axum server (`noetl/server`) rebuilding execution state from events (`WorkflowState::from_events` on-server or off-server worker drive via `__orchestrate__`). Commands flow over the EHDB command bus (`NOETL_COMMAND_BUS=ehdb`), not NATS JetStream; no `ProjectionWorker`, 1-second `Checkpointer`, or `ShardManager` lease loop exists, and orphan/stalled work is handled by the server's orphan-command and non-convergence sweeps (`src/handlers/orphan_sweep.rs`, `src/handlers/nonconvergence_sweep.rs`). |
| Data plane: Python `TempStore` (`noetl.core.storage.result_store`) with NATS K/V, S3/PVC/Postgres, and `StoreTier.DISK` | Server-mediated `noetl.result_store` via `PUT /api/result/{execution_id}` and `GET /api/result/resolve?ref=...`, returning `store: "db"` and `noetl://execution/<eid>/result/<name>/<id>` (`src/handlers/result_store.rs`, `src/services/result_store.rs`, `src/db/queries/result_store.rs`). An optional Feather/JSON result tier rides `PUT`/`GET /api/internal/objects/{*key}` (`src/handlers/objects.rs`), backed by `NOETL_OBJECT_STORE_BACKEND=postgres` (default, `noetl.object_store`) or `gcs` (`NOETL_OBJECT_STORE_GCS_BUCKET`, `src/services/object_backend.rs`). Workers reach NoETL-owned data only through the server API. |
| Result externalization: Postgres-specific `_externalize_rows_to_store`, `_extract_control_context` key blocklist, `kind: "temp_ref"` | Uniform worker-side externalization in `build_call_done_result` after producer-side credential scrubbing (`noetl/worker` `src/executor/command.rs`, `src/scrub.rs`); `noetl/tools` `src/tools/postgres.rs` returns `{columns, rows, row_count}` directly. Contexts up to `NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES` (default `102400` bytes / 100 KiB, not `10485760`) ride inline as `{status, context}`; `__orchestrate__` drive results always ride inline. Over-budget results follow a 5-step fallback chain (inline; durable `ResultRef` + same-node Arrow IPC/JSON shm `IpcHint`; durable `ResultRef` only; shm `IpcHint` only; `{status}` only) with `kind: "result_ref"`, a bounded 4 KiB `reference.extracted` summary (`MAX_EXTRACTED_BYTES = 4096`), and a stamped canonical logical URI `reference.uri` (`noetl://<tenant>/<project>/results/<eid>/<step>/<frame>/<row>/<attempt>`). |
| Reference resolution: eager server-side `mark_step_completed` and `_resolve_collection_if_reference` against `TempStore` | Worker-side lazy resolution (`resolve_context_references` / `step_needs_bulk_resolution` in `noetl/worker` `src/executor/command.rs`, `src/result_resolver.rs`): fetches full payloads only when a downstream template needs bulk data (otherwise keeping the 4 KiB `reference.extracted` summary), via `GET /api/result/resolve?ref=...` by default. When `NOETL_RESULT_URI_RESOLVE` or `NOETL_RESULT_MINT_AUTHORITATIVE` is enabled, workers try the Feather/JSON object tier first (canonical `reference.uri` to cell placement to derived physical key on `GET /api/internal/objects/{*key}`) and fail-safe fall back to `GET /api/result/resolve`. Tool-layer `result_fetch` (`noetl/tools` `src/tools/result_fetch.rs`) tries Arrow Flight gRPC first (`prefer: flight`), falling back to `GET /api/result/resolve` only on non-tabular or transport errors (Flight server errors do not fall back), or uses HTTP directly with `prefer: http`. |
| Tier rollout: `StoreTier.DISK` / `NOETL_STORAGE_CLOUD_TIER` | Rollout flags: `NOETL_RESULT_MATERIALIZER_ENABLED` (worker, opt-in shadow Feather/JSON materializer, `noetl/worker` `src/result_materializer.rs`), `NOETL_RESULT_PRODUCER_STAGE` (worker, opt-in best-effort emit-time staging, `noetl/worker` `src/result_producer_stage.rs`), `NOETL_RESULT_URI_RESOLVE` (worker, opt-in URN read path), `NOETL_RESULT_MINT_AUTHORITATIVE` (server and worker, opt-in authoritative URN tier), `NOETL_RESULT_STORE_DUAL_WRITE` (server, default `true`; setting `false` unconditionally skips the `noetl.result_store` INSERT without checking tier population, so it is only safe after producer staging and the authoritative URN tier are active and soaked), and `POST /api/internal/result-tier/gc` (`src/handlers/result_tier.rs`, internal-token gated, no-op unless `NOETL_RESULT_TIER_GC` is enabled, defaults to dry-run). |
| Loop collections: persisted in NATS K/V (`save_loop_collection` / `get_loop_collection`) with `{exec_id}.loop:{step}:{epoch_id}` state keys | Internal NATS K/V was removed from `noetl/server`; loop state and collections are reconstructed from events (see [NATS K/V Distributed Cache](./nats_kv_distributed_cache.md) and [Cursor Loop Implementation](./noetl_cursor_loop_implementation.md)). |
| Connection pools: separate main pool (`NOETL_POSTGRES_POOL_MAX_SIZE=32`) and dedicated background pool (`NOETL_BG_POOL_MAX_SIZE=4`) | Single shared `sqlx` pool per process when `NOETL_SHARDS` is unset (`src/config/database.rs`, `src/db/pool.rs`), configured with `POSTGRES_MAX_CONNECTIONS` (default `25`, matched to PgBouncer `default_pool_size = 25`), `POSTGRES_MIN_CONNECTIONS` (default `1`), and `POSTGRES_ACQUIRE_TIMEOUT` (default `30` s). Setting `NOETL_SHARDS` (and optional `NOETL_CLUSTER_DSN`) enables per-shard pools via `DbPoolMap`. |
| Configuration: `NOETL_POSTGRES_POOL_MAX_SIZE`, `NOETL_BG_POOL_MAX_SIZE`, `NOETL_CHECKPOINT_INTERVAL_MS`, `NOETL_SHARD_COUNT=16`, `NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES=10485760` | `NOETL_POSTGRES_POOL_MAX_SIZE`, `NOETL_BG_POOL_MAX_SIZE`, and `NOETL_CHECKPOINT_INTERVAL_MS` are not read by the Rust server. On `noetl/server`, `NOETL_SHARD_COUNT` defaults to `1` (disabled) and pairs with `NOETL_SHARD_INDEX` and opt-in `NOETL_EXECUTION_AFFINITY` for replica forwarding (`src/sharding.rs`). On `noetl/worker`, `NOETL_SHARD_INDEX`/`NOETL_SHARD_COUNT` are read for EHDB event-log shard ownership only when the `durable_segment` event-log backend is selected (`NOETL_EHDB_EVENTLOG_BACKEND`, default `local_reference`; `noetl/worker` `src/ehdb/eventlog_backend.rs`), while `NOETL_STATE_AFFINITY_ROUTE` (`noetl/worker` `src/sharding.rs`) is runtime-inert. `NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES` is read by `noetl/worker` with default `102400` (100 KiB). |

## Python-era data plane architecture

Every section from here to the end of the page is the original architecture record written for the
Python-era platform, which was removed in noetl/noetl `25bef859` (2026-08-30).

## 1. Overview

NoETL separates **control plane** (orchestration, routing, epoch barriers) from **data plane** (result payloads, loop collections, intermediate state). This document describes the production architecture after the April 2026 redesign, covering how data flows through the system, where it's stored, and how downstream consumers access it.

## 2. Core Principle

> Data flows through persistent storage. The control plane carries only references and scalar metadata.

Inspired by [RisingWave's streaming architecture](https://docs.risingwave.com/get-started/architecture) where operators exchange epoch-versioned references to shared state (Hummock / S3), not inline data. NoETL applies the same pattern to orchestration: tools persist results to TempStore, events carry compact `{status, reference, context}` envelopes, and downstream steps resolve references on demand.

## 3. Component Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     CONTROL PLANE                                │
│                                                                  │
│  Server (FastAPI)                                                │
│  ├─ handle_event() → evaluate next.arcs → issue commands         │
│  ├─ ProjectionWorker (async, per shard)                          │
│  ├─ Checkpointer (1-sec epoch barriers)                          │
│  ├─ ShardManager (lease-based ownership)                         │
│  └─ Reaper (expired claims)                                      │
│                                                                  │
│  Events carry:                                                   │
│    {status, reference: {kind, ref, store}, context: {scalars}}   │
│  Events do NOT carry: rows, columns, payloads, large dicts       │
├─────────────────────────────────────────────────────────────────┤
│                      DATA PLANE                                  │
│                                                                  │
│  TempStore (noetl.core.storage.result_store)                     │
│  ├─ NATS KV    (<1MB, execution-scoped, fast control-plane data) │
│  ├─ S3-compatible   (>1MB, preferred for result payloads)             │
│  ├─ PVC        (large files, DuckDB-readable)                    │
│  └─ Postgres   (queryable, relational)                           │
│                                                                  │
│  Loop collections: KV for small sets, object storage for large   │
│    save_loop_collection(exec_id, step, epoch_id, rows)           │
│    get_loop_collection(exec_id, step, epoch_id) → rows           │
├─────────────────────────────────────────────────────────────────┤
│                   WORKER (stateless)                              │
│                                                                  │
│  Tool execution → result data                                    │
│  ├─ Postgres tool: persist rows to TempStore                     │
│  ├─ HTTP tool: persist response to TempStore (if large)          │
│  └─ Emit event: {status, reference, context} only                │
│                                                                  │
│  _extract_control_context blocks: rows, columns, data, payload   │
│  _extract_control_context passes: reference dicts, scalars       │
└─────────────────────────────────────────────────────────────────┘
```

## 4. Data Flow: Postgres Tool

### Before (inline)

```
Postgres SELECT → {rows: [{...}, ...], row_count: 100, columns: [...]}
    ↓
event.result = {status: "ok", data: {rows: [...], row_count: 100}}
    ↓
context variable: {{ claim_patients.rows }} → inline array
    ↓
loop.in consumes rows directly from context
```

**Problems:** Event bloat (100KB+ per event), cold-state rebuild failure (rows not in event after context extraction strips them), pool exhaustion from large payloads, synthetic collection races.

### After (reference-based)

```
Postgres SELECT → result_data = [{...}, ...]
    ↓
_externalize_rows_to_store(result_data, execution_id, step_name)
    ↓
TempStore.put(rows) → TempRef {kind: "temp_ref", ref: "noetl://exec/.../rows", store: "kv|object-store"}
    ↓
event.result = {status: "ok", reference: {kind, ref, store}, context: {row_count: 100, columns: [...]}}
    ↓
mark_step_completed: eagerly resolves reference → caches rows in step_results
    ↓
{{ claim_patients.rows }} → resolved from step_results (real patient dicts)
    ↓
loop.in: _resolve_collection_if_reference() → TempStore.resolve() → real rows
    ↓
save_loop_collection(rows) → TempStore-backed persistence for cold-state recovery
```

## 5. Key Components

### 5.1 Postgres Tool Externalization

**File:** `noetl/tools/postgres/executor.py`

```python
async def _externalize_rows_to_store(result, *, execution_id, step_name):
    """Persist SELECT rows to TempStore. Return reference envelope."""
    rows = result.get("rows")
    if not rows or not execution_id:
        return result  # fallback: keep inline
    temp_ref = await default_store.put(
        execution_id=str(execution_id),
        name=f"{step_name}/rows",
        data=rows,
        scope=Scope.EXECUTION,
    )
    return {
        "status": result["status"],
        "reference": {"kind": "temp_ref", "ref": temp_ref.ref, "store": ...},
        "context": {"row_count": len(rows), "columns": result.get("columns")},
    }
```

Called after `collapse_results_to_last_command()` in the executor. Falls back to inline if TempStore is unavailable (backward compat for local/test).

### 5.2 Loop Collection Resolver

**File:** `noetl/core/dsl/engine/executor/common.py`

```python
async def _resolve_collection_if_reference(value):
    """If value is a reference envelope, resolve to actual data."""
    if not isinstance(value, dict):
        return value
    ref = value.get("reference")
    if isinstance(ref, dict):
        resolved = await default_store.resolve(ref)
        if isinstance(resolved, list):
            return resolved
    return value
```

Called in three places after rendering `loop.in` templates:
1. `transitions.py` — at dispatch time (fresh loop entry)
2. `rendering.py` — in `_ensure_loop_state_for_epoch` (cold-state hydration)
3. `commands.py` — in the fallback re-render path

### 5.3 Eager Reference Resolution

**File:** `noetl/core/dsl/engine/executor/state.py`

`mark_step_completed` is **async**. When a result carries `reference.kind = "temp_ref"`:

1. Resolve via `default_store.resolve(ref)` → actual rows list
2. Cache as `result["rows"] = resolved` in `step_results`
3. Promote context keys to top level (`row_count`, `columns`)

Templates like `{{ claim_patients.rows }}` work without playbook changes — the rows are in `step_results` at render time.

### 5.4 Context Extraction

**File:** `noetl/worker/nats_worker.py`

`_extract_control_context` blocked keys:

| Key | Status | Reason |
|---|---|---|
| `rows` | **Blocked** | Data plane — persisted to TempStore |
| `columns` | **Blocked** | Data plane — persisted alongside rows |
| `data`, `response`, `result`, `payload` | **Blocked** | Legacy inline transport shapes |
| `reference` (dict with `kind`) | **Passed through** | Control plane metadata |
| Scalars (status, row_count, etc.) | **Passed through** | Control plane routing |

### 5.5 Loop Collection Persistence

**Files:** `transitions.py`, `commands.py`

Real collections are persisted through TempStore at three points:
1. `transitions.py` — after rendering, before dispatch (all loop steps)
2. `commands.py:226` — first-entry path
3. `commands.py:~375` — epoch reset path

Guidance:
- NATS KV remains appropriate for small loop collections and scalar execution metadata.
- Loop collections or row payloads above about 1 MB route to the new
  `StoreTier.DISK` tier — a local SSD/NVMe cache with async spill to
  S3-compatible/GCS (phase 1). In phase 0, DISK writes transparently spill
  directly to the configured cloud tier (`NOETL_STORAGE_CLOUD_TIER`).
- The NATS Object Store tier was removed in phase 0 of the RisingWave
  alignment. Envelopes referencing `store: "object"` are auto-remapped
  to `store: "disk"` with a one-time deprecation warning. See
  [Storage and Streaming Alignment with RisingWave](noetl_storage_and_streaming_alignment.md).

Cold-state recovery in `rendering.py._ensure_loop_state_for_epoch`:
1. Try in-memory `existing_state.collection`
2. Try re-render template `{{ claim_patients.rows }}`
3. Try `nats_cache.get_loop_collection(exec_id, step, epoch_id)` ← **real data**
4. Last resort: synthetic `list(range(collection_size))` ← **accounting only**

### 5.6 Resolved Row List Wrapping

**File:** `noetl/core/dsl/engine/executor/common.py`

When `_merge_hydrated_step_result` resolves a reference to a raw list, it wraps it in a canonical data-view dict:

```python
{"rows": resolved_list, "row_count": len(resolved_list), "columns": columns}
```

This matches the shape of inline Postgres results so `{{ output.data.row_count }}` works in routing conditions.

## 6. Connection Pool Architecture

Two separate pools prevent background-task starvation during peak dispatch:

| Pool | Size | Purpose |
|---|---|---|
| **Main pool** | min=2, max=32 | Command dispatch, event handling, state queries |
| **Background pool** | min=1, max=4 | Checkpointer, ProjectionWorker, ShardManager, `get_snowflake_id()` |

**File:** `noetl/core/db/pool.py`

`get_pool_connection()` → main pool (command dispatch)
`get_bg_pool_connection()` → background pool (never starved by dispatch bursts)
`get_snowflake_id()` → background pool

## 7. Distributed Loop Execution Model

### Epoch Management

Each loop activation gets a deterministic epoch ID:

```
loop_{execution_id}_{step_name}_{attempt}
```

Where `attempt = COUNT(loop.done events for this step) + 1` from the DB. This ensures unique epoch IDs across re-entries — the `uidx_event_loop_done_loop_id` partial unique index prevents duplicate `loop.done` events.

### NATS KV Loop State

```
Key: {exec_id}.loop:{step}:{epoch_id}
Value: {
    collection_size: 100,
    completed_count: 0,
    scheduled_count: 0,
    iterator: "patient",
    mode: "parallel",
    event_id: "loop_..._1"
}
```

`set_loop_state` with `force_replace=True` on epoch reset — prevents the merge path from clamping `completed_count` to the prior epoch's value.

### Deduplication Guards

| Guard | Mechanism | Purpose |
|---|---|---|
| `command.issued` | `uidx_event_command_issued_command_id` | Prevent duplicate dispatch |
| `loop.done` | `uidx_event_loop_done_loop_id` | Prevent duplicate completion |
| `loop.fanin.completed` | `uidx_event_loop_fanin_completed` | Prevent duplicate fan-in |
| Re-entrant step | DB authority check on `command.completed` count | Allow re-dispatch when `completed_steps` stale from async batch acceptance |

## 8. Invariants

1. **Events are compact.** `event.result` carries `{status, reference, context}` — never inline row data for Postgres SELECT results.
2. **Data lives in TempStore.** Rows are persisted before the event is emitted. The reference is durable for the execution's lifetime.
3. **Loop collections are in NATS KV.** Saved at dispatch time with the real data (patient rows). Cold-state recovery restores from NATS KV before falling back to synthetic placeholders.
4. **Templates work unchanged.** `{{ step.rows }}` resolves transparently via eager resolution in `mark_step_completed`. No playbook DSL changes.
5. **Background tasks are never starved.** Dedicated pool (max=4) ensures checkpointer, projection worker, and snowflake ID generation always have connections.
6. **Epoch IDs are unique per re-entry.** DB-derived attempt counter prevents `loop.done` deduplication on natural loop restarts.

## 9. Configuration

| Env var | Default | Description |
|---|---|---|
| `NOETL_POSTGRES_POOL_MAX_SIZE` | 32 | Main connection pool max |
| `NOETL_BG_POOL_MAX_SIZE` | 4 | Background pool max |
| `NOETL_SHARD_COUNT` | 16 (2 for dev) | Execution shards for projection/checkpoint |
| `NOETL_CHECKPOINT_INTERVAL_MS` | 1000 (5000 for dev) | Epoch barrier cadence |
| `NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES` | 10485760 | Max context size before truncation |

## 10. Related Documents

| Document | Role |
|---|---|
| [Async/Sharded Architecture](./noetl_async_sharded_architecture.md) | Parent architecture spec (trigger removal, sharding, epochs) |
| [Reference-Only Event Results PRD](./reference-only-event-results-prd.md) | PRD that mandated this data plane separation |
| [Worker Communication](./noetl_worker_communication.md) | NATS/HTTP transport split |
| [Distributed Processing Plan](./noetl_distributed_processing_plan.md) | Original 5-phase plan (Phase 1 trigger material superseded) |
| [Schema Enhancements](./noetl_schema_enhancements.md) | DDL reference for indexes and event types |
