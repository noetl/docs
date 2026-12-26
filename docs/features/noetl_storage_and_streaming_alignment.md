---
sidebar_position: 50
title: Storage and Streaming Alignment with RisingWave
---

:::caution[Python-era architecture proposal]
The sections from [Python-era storage and streaming alignment](#python-era-storage-and-streaming-alignment)
to the end of the page describe a Python-era proposal to align NoETL's `TempStore`, streaming execution,
and playbook DSL (`source`/`table`/`mv`/`sink`) with RisingWave. The Python platform was removed in
noetl/noetl `25bef859` (2026-08-30), and the RisingWave disk-cache pools, `noetl-compactor` role,
1-second barrier cadence, and declarative `source`/`table`/`mv`/`sink` step kinds were not implemented on
the Rust platform.
[Storage and streaming alignment on the Rust platform](#storage-and-streaming-alignment-on-the-rust-platform)
describes how storage, result externalization, EHDB tiers, sharding, and streaming primitives work today.
:::

## Storage and streaming alignment on the Rust platform

Checked on 2026-12-25 against noetl/server v4.11.4 (`99388d1f`), noetl/worker `main` (`bb20bda1`,
post-v7.1.0), noetl/tools v6.6.0 (`293bdd18`), and noetl/cli v9.27.0 (`beb1a9f5`). File paths below are
in noetl/server unless another repository is named. For result-store details and connection pooling, see
[NoETL Data Plane Architecture](./noetl_data_plane_architecture.md).

The Rust platform did not adopt RisingWave's architecture, two-pool local disk cache, barrier/checkpoint
coordinator, compactor role, or declarative `source`/`table`/`mv`/`sink` step kinds. Instead, it separates
control-plane events from large result payloads through server-mediated result and object APIs, replaces
NATS JetStream command transport with the EHDB command bus, embeds opt-in EHDB storage tiers in the
worker, and implements incremental message consumption through the `subscription` tool, the
`WORKER_MODE=subscription` listener runtime, and cursor loops.

### Event log, command bus, and EHDB tiers

- **Authoritative event store.** PostgreSQL's `noetl.event` table remains the authoritative append-only
  execution event store, alongside control-plane tables such as `noetl.execution`. `noetl.result_store` is
  demoted to a transitional dual-write fallback when `NOETL_RESULT_MINT_AUTHORITATIVE` is enabled on
  workers, and inserts into `noetl.result_store` are skipped when `NOETL_RESULT_STORE_DUAL_WRITE=false` on
  the server. `noetl.object_store` holds object bytes whenever the effective object backend is Postgres
  (the default when `NOETL_OBJECT_STORE_BACKEND` is unset or unrecognized, and the fallback when `gcs` is
  selected without `NOETL_OBJECT_STORE_GCS_BUCKET`), while `gcs` with a non-empty bucket stores object
  bytes in GCS.
- **Command bus.** NATS JetStream is no longer the server-to-worker command transport. `NOETL_COMMAND_BUS`
  is required with no default and explicitly rejects `nats` because the NATS command bus was removed. It
  accepts `ehdb` (the production setting) or the transitional `shadow` value, which still publishes to EHDB
  but logs a NATS-removed error on every command notification that reaches the bus-publish path and only
  warns if the EHDB publish fails (`src/command_bus.rs`, `src/handlers/execute.rs`).
- **Embedded EHDB tiers.** The worker embeds `ehdb-reference` v0.15.1 (`noetl/worker` `Cargo.toml`). Its
  per-tier `off` / `shadow` / `primary` selection matrix covers the five `PlatformTier` values
  `EventLog`, `Projection`, `Kv`, `Object`, and `Vector` (`noetl/worker` `src/ehdb/backends.rs`).
  Separately, the durable tier service's `StoreTier` enum defines `EventLog`, `Projection`, `Catalog`,
  `Kv`, and `Object` (`noetl/worker` `src/ehdb/store_tier.rs`), of which `SERVE_WIRED_TIERS` lists
  `eventlog` and `projection` (`noetl/worker` `src/ehdb/primary_serve.rs`); for `projection`, only the
  worker write path consults that primary-serve decision, while server projection reads are selected
  independently by `NOETL_EHDB_PROJECTION_READ_SOURCE` (`src/handlers/ehdb_projection_read.rs`,
  `src/services/orch_snapshot.rs`): `postgres` (default) reads `noetl.projection_snapshot`, while `verify`,
  `tier`, and `wal` can serve validated state from the EHDB projection tier.
- **Worker EHDB event-log backend.** `NOETL_EHDB_EVENTLOG_BACKEND` defaults to `local_reference`
  (pod-local JSONL). Selecting `durable_segment` switches the EHDB event-log tier to segmented,
  CRC-framed, `fsync`'d files with shared-medium replication (`noetl/worker`
  `src/ehdb/eventlog_backend.rs`).

### Result storage, object tier, and Arrow IPC

- **Uniform externalization.** In `build_call_done_result` (`noetl/worker` `src/executor/command.rs`),
  scrubbed step results up to `NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES` (default `100 * 1024` = 102,400
  bytes) ride inline in the event payload. Control-plane `__orchestrate__` drive results always stay
  inline regardless of size so the server can decode them without a store round-trip.
- **Server-mediated result store.** Over-budget results are uploaded to `PUT /api/result/{execution_id}`
  (`src/handlers/result_store.rs`, `src/services/result_store.rs`), which returns `store: "db"` and a
  `noetl://execution/<eid>/result/<name>/<id>` URI resolved via `GET /api/result/resolve?ref=...`. When
  `NOETL_RESULT_STORE_DUAL_WRITE=false` (default `true`), the handler mints the URI without inserting
  into `noetl.result_store`. Producer staging (`NOETL_RESULT_PRODUCER_STAGE`) must be enabled on every
  producing worker before disabling dual-write: the result materializer
  (`NOETL_RESULT_MATERIALIZER_ENABLED`, which also requires `NOETL_RESULT_MATERIALIZER_SOURCE`;
  `noetl/worker` `src/result_materializer.rs`) fetches missing payloads via `GET /api/result/resolve` and
  therefore cannot populate the object tier on its own once dual-write is off, and producer staging is
  best-effort so a staging failure has no durable fallback when dual-write is off. `GET /api/result/resolve`
  falls back only to `.json` objects in the object tier; tabular results tiered as Arrow Feather return
  404 there and require worker-side `resolve_by_urn` (`src/services/result_store.rs`).
- **Object tier (Feather/JSON).** An optional object tier rides `PUT`/`GET /api/internal/objects/{*key}`
  (`src/handlers/objects.rs`), backed by `NOETL_OBJECT_STORE_BACKEND=postgres` (default,
  `noetl.object_store`) or `gcs` (`NOETL_OBJECT_STORE_GCS_BUCKET`, falling back to Postgres with a
  warning if the bucket is unset; `src/services/object_backend.rs`). S3 is not a server object-store
  backend. On the worker, `NOETL_RESULT_PRODUCER_STAGE` enables direct producer writes to the object tier
  (`noetl/worker` `src/result_producer_stage.rs`), `NOETL_RESULT_URI_RESOLVE` enables object-tier URI
  resolution (`resolve_by_urn`), and `NOETL_RESULT_MINT_AUTHORITATIVE` also enables the authoritative
  materializer writer (requiring `NOETL_RESULT_MATERIALIZER_SOURCE`) and switches the emitted `_ref`
  accessor to the canonical URI (`noetl/worker` `src/result_resolver.rs`, `src/executor/command.rs`).
- **Same-node Arrow IPC cache.** For over-budget results, the worker makes a best-effort write to
  `noetl-arrow-cache` (`ArrowIpcSharedMemoryCache`) — encoding tabular `{columns, rows}` outputs as Arrow
  IPC stream bytes (`noetl/tools` `src/arrow_codec.rs`) and non-tabular outputs as JSON — and attaches an
  `ipc` (`IpcHint`) field to the `result_ref` envelope when that write succeeds (`noetl/worker`
  `src/executor/command.rs`). If shared-memory staging fails, the durable `result_ref` is emitted without
  `ipc`; if the durable `PUT` fails, the worker degrades to a shm-only `kind: "arrow_ipc"` hint; if both
  fail, it emits a status-only result. No Rust worker or tool consumer currently reads
  `ArrowIpcSharedMemoryCache` back: the worker resolves references automatically during template/context
  binding (`resolve_context_references` in `noetl/worker` `src/executor/command.rs`, which uses
  `resolve_by_urn` for Feather/JSON object-tier reads only when `NOETL_RESULT_URI_RESOLVE` or
  `NOETL_RESULT_MINT_AUTHORITATIVE` is set, and otherwise calls `GET /api/result/resolve`), and playbooks
  can fetch JSON references explicitly through the `artifact` tool (`action: get`, which delegates
  internally to `result_fetch` and falls back to HTTP `/api/result/resolve` when no Flight service is
  available, so it cannot fetch Feather-only tabular results; `result_fetch` itself is not a
  playbook-admitted `ToolKind`).
- **DuckDB and cloud storage tools.** `duckdb` and `ducklake` are playbook tool kinds rather than a
  `TempStore` tier. Both remain registered regardless of build features: `duckdb-integration` selects the
  real DuckDB implementation instead of a stub that returns an opt-in error, while `ducklake` is compiled
  unconditionally and delegates to `DuckdbTool` (`noetl/tools` `src/tools/mod.rs`, `src/tools/ducklake.rs`).
  `ToolKind::Gcs` is retired and unimplemented by workers (`orchestrate-core/src/playbook.rs`), and there
  is no `s3` `ToolKind`.

### Streaming, subscriptions, and spooling

- **No RisingWave DSL step kinds.** Declarative `source`, `table`, `mv`, and `sink` step kinds do not
  exist. A playbook `Step` recognizes and retains only `step`, `desc`, `spec`, `when`, `args`, `vars`
  (parsed and ignored), `set`, `loop`, `tool`, and `next`, and every step requires a `tool`
  (`orchestrate-core/src/playbook.rs`, `orchestrate-core/src/parse.rs`). Unknown scalar keys such as
  `kind:`, `upstream:`, `storage:`, `delivery:`, `schema:`, or `primary_key:` are ignored on the
  execute path and only produce warnings when warning collection is enabled (`parse_playbook_with`).
- **Bounded subscriptions and NATS tool.** Playbook steps consume messages incrementally via
  `tool.kind: subscription` (`noetl/tools` `src/tools/subscription.rs`, `src/tools/source/`), which
  supports bounded `poll` for `nats`, `pubsub`, `kafka`, and `timer` sources; out-of-band
  `ack`/`nack`/`term` are implemented for `nats` and `pubsub` only (`kafka` and `timer` return an
  unsupported-operation error; `noetl/tools` `src/tools/source/mod.rs`), and `extend` / `publish` are
  Pub/Sub-only. The `nats` tool (`noetl/tools` `src/tools/nats.rs`) also exposes bounded `js_consume`
  and playbook-facing NATS KV and Object Store operations.
- **Continuous subscription runtime and store-and-forward spooling.** In addition to the bounded playbook
  tool, workers can run in `WORKER_MODE=subscription` (`noetl/worker` `src/main.rs`,
  `src/subscription.rs`), holding a `kind: Subscription` catalog resource's source open and dispatching an
  execution per received message. Optional `spool:` store-and-forward buffering belongs to that
  `kind: Subscription` resource (`noetl/worker` `src/spool_runtime.rs`, `noetl/tools` `src/spool/mod.rs`)
  and supports `spool.backend` values `nats_object` (default), `local_disk`, `gcs`, and `s3`. Under
  `spool.backend: nats_object`, circuit-breaker state is persisted in the `noetl_subscription_circuit` NATS
  KV bucket — the only remaining live internal platform NATS KV write path in the worker (playbook steps
  can still call `kv_put` via `tool.kind: nats`).
- **Iteration.** Playbooks express incremental batch work with `loop.spec.mode: cursor` (`loop.cursor.claim`
  and `loop.spec.frame`, of which only `max_rows` and `row_concurrency` are read by the orchestrator; the
  other frame fields are advisory) rather than a RisingWave Source/Table/MV/Sink chain.

### Sharding, vnodes, and execution affinity

- **Partitioning.** Executions map to 4,096 partitions using xxHash64 (fixed seed `0`) over the 8
  little-endian bytes of `execution_id`, then `partition % NOETL_SHARD_COUNT` (default `1`;
  `NOETL_SHARD_COUNT` should divide 4,096 so partition compatibility holds; `src/sharding.rs`).
- **Execution affinity.** Server-side `NOETL_EXECUTION_AFFINITY` is opt-in (default `false`) and becomes
  active only together with `NOETL_SHARD_COUNT > 1` and `NOETL_PEER_URL_TEMPLATE` (`src/affinity.rs`,
  `src/state.rs`). On the worker, `AffinityConfig` (`noetl/worker` `src/sharding.rs`) is runtime-inert
  after the NATS pull loop was removed; no cooperative NAK steering runs. Worker `NOETL_SHARD_INDEX` and
  `NOETL_SHARD_COUNT` apply only to worker EHDB event-log shard ownership when
  `NOETL_EHDB_EVENTLOG_BACKEND=durable_segment` is selected (`noetl/worker`
  `src/ehdb/eventlog_backend.rs`), and are ignored under the default `local_reference` backend.
- **No barriers or compactor.** There is no 1-second barrier/checkpoint coordinator and no
  `noetl-compactor` service.

### Comparison with the Python-era proposal below

| Python-era proposal below | Rust platform |
| --- | --- |
| Python `TempStore` with `MEMORY` / `KV` / `DISK` / `S3` / `GCS` / `DB` / `DUCKDB` / `EVENTLOG` router | Uniform worker externalization (`<= 100 KiB` inline by default) to `PUT /api/result/{execution_id}` (`store: "db"`) and optional `/api/internal/objects/{*key}` tier (`postgres` default or `gcs`). |
| Two-pool local `DISK` cache (`NOETL_STORAGE_LOCAL_*`, `DiskCacheBackend`, `recover_mode=Quiet`) | Not implemented on the Rust platform. None of the `NOETL_STORAGE_LOCAL_*` env vars exist. |
| `NOETL_STORAGE_CLOUD_TIER=s3\|gcs` and `NOETL_S3_ENDPOINT` | Not implemented in the platform runtime (`NOETL_S3_ENDPOINT` appears only in an env-gated S3 spool test). Server object tier uses `NOETL_OBJECT_STORE_BACKEND=postgres\|gcs` and `NOETL_OBJECT_STORE_GCS_BUCKET`; S3 is not a server object-store backend. |
| Tier 1.5 same-node Arrow IPC shared memory with consumer read + fallback | Worker makes a best-effort write to `noetl-arrow-cache` (Arrow IPC for tabular outputs, JSON otherwise) and attaches `ipc` (`IpcHint`) on `result_ref`, but no Rust consumer reads the shm cache back today. |
| NATS JetStream command transport; NATS Object Store removed | NATS command bus removed (`NOETL_COMMAND_BUS` requires `ehdb` or transitional `shadow` and rejects `nats`). Playbook `nats` tool still supports NATS KV/Object/JetStream, and `WORKER_MODE=subscription` spooling defaults to `spool.backend: nats_object` with `noetl_subscription_circuit` KV. |
| Declarative `source` / `table` / `mv` / `sink` step kinds | Not implemented. Use `tool.kind: subscription` (or `WORKER_MODE=subscription` listeners) and `loop.spec.mode: cursor`. |
| 1-second barrier cadence, `noetl-compactor`, formalized vnodes | No barrier coordinator or compactor. Executions hash to 4,096 partitions then `% NOETL_SHARD_COUNT` (default `1`); `NOETL_EXECUTION_AFFINITY` is opt-in; worker `AffinityConfig` is runtime-inert. |
| Migration shims (`store: object` rewrite, `StoreTier.OBJECT`, `nats_object://` `StorageDeprecationError`) | Python-only and removed with the Python platform; none exist in Rust. |

## Python-era storage and streaming alignment

Every section from here to the end of the page is the original architecture proposal, written for the
Python-era platform, which was removed in noetl/noetl `25bef859` (2026-08-30).

# NoETL Storage and Streaming Alignment with RisingWave

## Summary

NoETL's TempStore and distributed-runtime model are being aligned with
[RisingWave's architecture](https://docs.risingwave.com/get-started/architecture)
to adopt a proven, standards-based mental model for:

- **Storage:** a three-tier hot → warm → cold hierarchy (memory → local disk cache → object storage),
  mirroring RisingWave's [disk cache](https://docs.risingwave.com/get-started/disk-cache).
- **Execution:** a streaming actor + barrier/checkpoint model, with clear
  separation between control plane (metadata, scheduling) and data plane
  (payload, state).
- **DSL primitives:** first-class [Source / Table / Materialized View / Sink](https://docs.risingwave.com/get-started/source-table-mv-sink)
  tool kinds that compose into pipelines, replacing hand-rolled
  loop/reduce/fan-out patterns where applicable.

This is a multi-phase effort. This document is the anchor for the
mapping and the staging plan.

:::note[Proposal, not implemented]
None of the step kinds `source`, `table`, `mv` or `sink` exist on server v3.165.5. A step
has no `kind:`, `upstream:`, `storage:` or `delivery:` key, and it needs a `tool`
(`Step`, `orchestrate-core/src/playbook.rs`). The YAML on this page is the proposed
phase-2 syntax. The server refuses it today.
:::

## Why RisingWave

RisingWave solves the same fundamental problem NoETL is growing into:
maintaining incremental state over continuously arriving work items
with strong replay guarantees and low per-iteration overhead. The
PFT (patient-facility-throughput) load test exposes the cost of
re-inventing primitives RisingWave has already formalized:

- In-flight work queue (pft_test_patient_work_queue) ≈ RW **Table** with
  offsets.
- Per-facility aggregation (validate_facility_results / log_facility_validation) ≈ RW **Materialized View**.
- Final sink (pft_test_validation_log) ≈ RW **Sink**.
- Paginated fetch_X steps ≈ RW **Source** with a downstream **Table**.

Adopting RisingWave's vocabulary gives NoETL a well-understood failure /
recovery / scaling story without rebuilding one from scratch.

## Architecture mapping

| RisingWave | NoETL today | NoETL post-alignment |
| --- | --- | --- |
| Meta Node | `noetl-server` (scheduling, catalog) | `noetl-server` + formal barrier/checkpoint coordinator |
| Streaming Node | `noetl-worker` | `noetl-worker` runs per-step actors with local state + disk cache |
| Serving Node | server HTTP API + gateway | unchanged — PG-compat frontend for ad-hoc queries |
| Compactor Node | *absent* | new `noetl-compactor` role (phase 3) managing disk-cache LSM compaction |
| Actor | ad-hoc `command` execution | command execution tagged with actor id + vnode |
| vnode | `NOETL_SHARD_COUNT` (latent) | formalized hash-partitioned state shard |
| Barrier | `command.issued → command.completed` | formal 1-s barrier cadence flowing server → workers → back |
| Control plane | `noetl.event` / `noetl.command` / `noetl.execution` | unchanged |
| Data plane | TempStore (KV / Object / S3 / GCS / DB) | **TempStore restructured into Memory / Disk / Cloud**; NATS Object Store removed |

## Current implementation status

The event-store design prompt describes the long-term three-layer platform:
event stream, projection/state store, and payload reference/shared cache. The
current NoETL implementation has shipped the reference-first payload layer and
the first same-node IPC accelerator pieces, while the fully swappable event
stream and projection-store adapters remain roadmap work.

Implemented now:

- PostgreSQL remains the authoritative append-only execution event store and
  projection backend.
- NATS JetStream is the command-notification transport for workers, not the
  authoritative event log.
- Result envelopes carry lightweight `ResultRef` / `TempRef` pointers instead
  of large inline payloads.
- `IpcHint` metadata can be attached to a result reference for same-node Arrow
  IPC access.
- Cursor workers can serialize claimed frames as Arrow streaming IPC bytes,
  store the durable payload, and attach a best-effort shared-memory hint.
- Resolution tries the IPC hint when valid and falls back to the durable
  reference when the hint is missing, expired, evicted, or not local to the
  node.
- Worker metrics expose IPC admission, read hit/miss, fallback, and hit-ratio
  counters for Phase 3 evidence.

Not yet generalized:

- Event stream adapters for Kafka, Pub/Sub, Event Hubs, Kinesis, and MSK.
- Projection/state adapters for Firestore, DynamoDB, Cosmos DB, Cassandra,
  ClickHouse, OpenSearch, and vector databases.
- Cross-language Rust/Python Arrow shared-memory interoperability as a stable
  public contract.
- Cluster-wide shared memory. Tier 1.5 is intentionally same-node only.

The live Phase 3 proof exercised the shipped path end to end: a distributed
cursor frame produced Arrow IPC bytes, emitted an IPC hint, read via shared
memory, evicted the hint, then confirmed durable fallback returned the same
rows. The validation bundle required worker IPC evidence and passed.

## Storage tiers after alignment

| Tier | Backend | Size band | Scope | Survives pod restart? |
| --- | --- | --- | --- | --- |
| `MEMORY` | in-process dict | `< 10 KB` | step | No |
| `KV` | NATS JetStream KV | `< 1 MB` | execution | Yes (distributed) |
| **`IPC` / Tier 1.5** | same-node shared memory carrying Arrow IPC bytes | frame-scoped tabular payloads | lease-bound execution accelerator | No; falls back to durable ref |
| **`DISK` (new)** | local NVMe/SSD cache (PVC) | `1 MB – 10 MB` primary; larger with spill | execution / workflow | Yes (warm-start via `recover_mode=Quiet`) |
| `S3` | S3 / S3-compatible object store (S3 endpoint) | any | execution / workflow / forever | Yes (durable) |
| `GCS` | Google Cloud Storage | any | execution / workflow / forever | Yes (durable) |
| `DB` | PostgreSQL | queryable | workflow / forever | Yes |
| `DUCKDB` | local DuckDB | analytics | step / execution | No (step) |
| `EVENTLOG` | inline in event payload | `< 65 KB` | execution | Yes (via event stream) |

The `OBJECT` tier backed by NATS JetStream Object Store is **removed**.
It was experimental, had weak recovery semantics, and overlapped
functionally with DISK + cloud for every size band.

### Router behaviour

```
size < 10 KB          → MEMORY
size < 1 MB           → KV
cursor frame rows     → durable ref + optional IPC hint
size >= 1 MB          → DISK
                           ├── in-process: local cache (hot read)
                           └── async spill: cloud tier (durable)
access_pattern=query  → DB
force_tier=<x>        → <x>
```

A `DISK` write is locally cached on the worker and asynchronously
uploaded to the configured cloud tier so durability matches cloud
storage semantics while read latency matches local SSD.

The `IPC` tier is not selected as a durable store. It is attached as an
optional `ipc` hint on a durable result reference. Consumers use it only when
the hint is local, unexpired, and readable; otherwise they resolve the durable
reference normally.

### Disk cache internals (phase 1)

Following RisingWave's split, the DISK tier maintains two caches per
worker, sized independently:

| Pool | Purpose | Default capacity | Config |
| --- | --- | --- | --- |
| meta cache | TempRef metadata, small-payload pointers | ~10 % of total | `NOETL_STORAGE_LOCAL_META_CACHE_CAPACITY_MB` |
| data cache | payload blocks (1 MB–10 MB typical) | ~90 % of total | `NOETL_STORAGE_LOCAL_DATA_CACHE_CAPACITY_MB` |

Each pool has its own:

- **`capacity_mb`** — disk budget.
- **`insert_rate_limit_mb`** — write throttle (RW recommends ~90 % of
  benchmarked sequential write on local SSD, 50–80 % on cloud block
  storage).
- **`recover_mode`** — `None` for cold start, `Quiet` to reload cache
  contents after pod restart (the dominant mode for scaling and warm
  failover).
- **`data_refill_levels`** — which LSM levels pre-load into cache
  (default 0–6).

### Cloud tier selection

One env var picks the durable backend:

```
NOETL_STORAGE_CLOUD_TIER=s3   # default; S3-compatible object store uses this with NOETL_S3_ENDPOINT override
NOETL_STORAGE_CLOUD_TIER=gcs
```

S3-compatible object store is not a separate tier — it is S3 with a custom endpoint. Existing
`NOETL_S3_BUCKET`, `NOETL_S3_REGION`, and (new) `NOETL_S3_ENDPOINT`
variables configure it.

## DSL primitives — Source / Table / MV / Sink (phase 2)

Today every NoETL tool is imperative: fetch, execute, render. Phase 2
adds four declarative tool kinds that map directly onto RisingWave
objects:

### `kind: source`

Pass-through ingress. No checkpoint, no offset tracking. Suitable for
HTTP GET, Postgres SELECT (non-CDC), file read, S3 list. Cannot be
resumed mid-stream.

```yaml
- step: facility_source
  kind: source
  tool:
    kind: postgres
    auth: pg_k8s
    query: |
      SELECT facility_mapping_id FROM pft_test_facilities WHERE active
```

### `kind: table`

Persistent, checkpointable, queryable. Required for CDC ingress
(RisingWave rule: CDC streams must materialize into a Table before
query). Offsets and state are tracked; step can be replayed.

```yaml
- step: facility_work_queue
  kind: table
  storage: disk             # or s3, db
  schema:
    - facility_mapping_id: int
    - data_type: text
    - patient_id: int
    - status: text
  primary_key: [facility_mapping_id, data_type, patient_id]
```

### `kind: mv`

Incremental materialization over one or more upstream Source / Table.
Recomputes only affected rows on update.

```yaml
- step: facility_done_agg
  kind: mv
  upstream: facility_work_queue
  query: |
    SELECT facility_mapping_id,
           COUNT(*) FILTER (WHERE status = 'done') AS done_count
    FROM facility_work_queue
    GROUP BY facility_mapping_id
```

### `kind: sink`

Typed egress with explicit delivery semantics.

```yaml
- step: validation_sink
  kind: sink
  upstream: facility_done_agg
  delivery: at_least_once      # or exactly_once
  tool:
    kind: postgres
    auth: pg_k8s
    table: pft_test_validation_log
```

**Chaining rule** (from RisingWave): a sink's upstream cannot be a raw
source. It must be a table or MV. This ensures proper checkpointing.

### Loops and until-do under this model

RisingWave does not have native recursion — iteration is expressed as a
draining Source + downstream Table + Sink writing back:

```
Source(pending queue)  →  Table(work state)  →  MV(per-group agg)  →  Sink(write + pop)
```

The loop terminates when the source drains. `until X done` = source
empty + downstream barrier aligned.

The PFT facility loop rewritten in phase 2 would look like:

```yaml
- step: facility_source
  kind: source
  tool:
    kind: postgres
    query: "SELECT facility_mapping_id FROM pft_test_facilities WHERE active"

- step: facility_state
  kind: table
  storage: disk
  upstream: facility_source

- step: facility_agg
  kind: mv
  upstream: facility_state
  query: |
    SELECT facility_mapping_id, count_done, count_total
    FROM facility_state
    ...

- step: validation_sink
  kind: sink
  upstream: facility_agg
  delivery: at_least_once
  tool:
    kind: postgres
    table: pft_test_validation_log
```

No imperative `load_next_facility → mark_facility_processed` cycle; the
framework drains the source and runs the MV incrementally per arrival.

## Phasing

### Phase 0 — this milestone (storage shape + reservations)

- Remove `StoreTier.OBJECT` and `NATSObjectBackend` entirely from
  `noetl/core/storage/`.
- Reserve `StoreTier.DISK` in the enum with a placeholder backend that
  raises `NotImplementedError("phase 1")`; router routes `>= 1 MB` →
  `DISK`, which temporarily falls back to the configured cloud tier
  until phase 1 ships.
- Introduce and document env vars:
  - `NOETL_STORAGE_CLOUD_TIER` — **active** (`s3` default, `gcs`
    alternative).
  - `NOETL_S3_ENDPOINT` — active; enables S3-compatible object store.
  - `NOETL_STORAGE_LOCAL_CACHE_DIR` — reserved.
  - `NOETL_STORAGE_LOCAL_META_CACHE_CAPACITY_MB` — reserved.
  - `NOETL_STORAGE_LOCAL_DATA_CACHE_CAPACITY_MB` — reserved.
  - `NOETL_STORAGE_LOCAL_CACHE_INSERT_RATE_MB` — reserved.
  - `NOETL_STORAGE_LOCAL_CACHE_RECOVER_MODE` — reserved (`None` |
    `Quiet`).
- Back-compat: payloads / playbook fields still carrying `store: object`
  warn once per process and auto-map to `DISK` (which falls back to
  cloud in phase 0). One-release shim.
- Update DSL schemas and fixtures; scrub ConfigMaps; refresh all
  reference docs.

### Phase 1 — disk cache backend

- Implement `DiskCacheBackend` with the two-pool split (meta + data),
  per-pool `capacity_mb` + `insert_rate_limit_mb` + `recover_mode`.
- Async spill to cloud; memoize by content hash.
- Warm-start from disk on worker restart (`recover_mode=Quiet`).
- PVC mount recommendations for kind and GKE (see below).
- Validation: rerun `test_pft_flow` and measure cache-hit-rate during
  replay.

#### PVC mount guidance (phase 1)

The disk cache lives under `NOETL_STORAGE_LOCAL_CACHE_DIR`
(default `/opt/noetl/data/disk_cache`). That path is inside the
`NOETL_DATA_DIR` tree, which workers already mount from a shared PVC.
So in practice **no new PVC is required** — the existing worker volume
hosts the cache.

| Environment | Mount strategy | Notes |
| --- | --- | --- |
| **Local kind (Podman)** | `noetl-data-shared` PVC (RWX, 10 Gi) backed by `hostPath` on the Podman VM node | Already wired in `ci/manifests/noetl/pvc-noetl-data.yaml`; no change needed. |
| **GKE dev / preview** | `noetl-data-shared` PVC with `storageClassName: standard-rwx` (Filestore) | Existing Helm defaults. Filestore IOPS are the cap; tune `NOETL_STORAGE_LOCAL_CACHE_INSERT_RATE_MB` accordingly. |
| **GKE prod / high-throughput** | Prefer per-worker PVC with `storageClassName: premium-rwo` (PD-SSD) and use `StatefulSet` for workers so each pod has a private cache | Requires switching the worker workload from `Deployment` to `StatefulSet`; deferred to phase 3. |

Sizing rules of thumb:

- **Data pool capacity** = 2× the median per-execution externalized
  payload size × `worker.replicas`. For `test_pft_flow` with the current
  claim batch of 200, 2 GB/worker is comfortable.
- **Meta pool capacity** = 10 % of the data pool, never less than
  128 MB (covers the TempRef metadata hot path).
- **Insert rate** = ~90 % of benchmarked sequential write on local
  NVMe (local kind), 50–80 % on cloud block storage (GKE PD / Filestore).
  The default 200 MB/s is a safe NVMe value.
- **Total PVC size** ≥ `data + meta + 25 % eviction headroom`, so a 2 GB
  data pool + 256 MB meta pool needs at least ~3 GB PVC. The shared
  10 Gi default leaves plenty of room even if the pool grows during
  bursts.

Env var wiring (see `repos/ops/automation/helm/noetl/values.yaml`
and `repos/noetl/ci/manifests/noetl/configmap-worker.yaml`):

```yaml
NOETL_STORAGE_CLOUD_TIER: "s3"         # or "gcs"
NOETL_S3_ENDPOINT: "http://object-store.object-store.svc.cluster.local:9000"
NOETL_STORAGE_LOCAL_CACHE_DIR: "/opt/noetl/data/disk_cache"
NOETL_STORAGE_LOCAL_DATA_CACHE_CAPACITY_MB: "2048"
NOETL_STORAGE_LOCAL_META_CACHE_CAPACITY_MB: "256"
NOETL_STORAGE_LOCAL_CACHE_INSERT_RATE_MB: "200"
NOETL_STORAGE_LOCAL_CACHE_RECOVER_MODE: "Quiet"
```

### Phase 2 — Source / Table / MV / Sink tool kinds

- DSL schema entries for the four kinds.
- Runtime: Source = existing `kind: http|postgres|file` with
  `checkpoint=none`; Table = Source + state persistence (disk + cloud);
  MV = Table + incremental aggregation expression; Sink = existing
  `kind: postgres|http|s3` with delivery semantics tagged.
- Port one piece of `test_pft_flow` (per-facility aggregation) as the
  validation target.

### Phase 3 — barrier/checkpoint + compactor role

- Formal 1-s barrier cadence; barrier-aligned MV emission.
- `noetl-compactor` deployment consuming disk-cache LSM metrics.
- Actor / vnode formalized on top of `NOETL_SHARD_COUNT`.

## Migration guidance for callers

### Existing ResultRef / TempRef envelopes

An envelope arriving with `store: "object"` is auto-mapped to
`store: "disk"` and a warning is logged:

```
[storage] DEPRECATED: store='object' is removed; rewriting to 'disk'.
Ref: noetl://execution/.../result/.../abc123
```

Playbook YAML containing `store: object` similarly maps to `disk` at
load time.

### Explicit `force_tier` callers

Python callers passing `StoreTier.OBJECT` must switch to
`StoreTier.DISK` or the desired cloud tier. The enum value is removed
in phase 0; imports referencing `StoreTier.OBJECT` fail at import time,
so the migration is discoverable.

### Artifact URIs

`nats_object://<bucket>/<key>` URIs in stored artifacts raise a clear
`StorageDeprecationError` with migration guidance. A one-shot migration
script (phase 1) will copy outstanding `nats_object://` artifacts into
the configured cloud tier and rewrite the references.

## References

- RisingWave disk cache: https://docs.risingwave.com/get-started/disk-cache
- RisingWave architecture: https://docs.risingwave.com/get-started/architecture
- RisingWave Source/Table/MV/Sink: https://docs.risingwave.com/get-started/source-table-mv-sink
- Prior NoETL data plane separation: `docs/features/noetl_data_plane_architecture.md`
- Phase 0 tracking: see inbox entry and sync note referenced in `repos/ai-meta`.
