# NATS K/V Distributed Cache

:::caution[Python-era implementation record]
The sections from [Python-era NATS K/V cache](#python-era-nats-kv-cache) to the end of the
page describe the Python-era `NATSKVCache` (`noetl/core/cache/nats_kv.py`) and `engine.py`
loop-state cache (`noetl_execution_state` bucket). The Python platform was removed in
noetl/noetl `25bef859` (2026-08-30). [Distributed state and KV on the Rust platform](#distributed-state-and-kv-on-the-rust-platform)
describes how the current Rust server and worker handle execution state, loop state, and KV storage.
:::

## Distributed state and KV on the Rust platform

Checked on 2026-12-20 against noetl/server v4.11.2 (`95c9016`) and noetl/worker `6c6c6d6`. File paths below are in noetl/server unless noetl/worker is named.

The Rust server does not use NATS JetStream K/V. `async-nats` is not a dependency in `Cargo.toml`, and neither noetl/server nor noetl/worker defines a `noetl_execution_state` bucket or a `NATSKVCache` class. Loop state is part of event-sourced `WorkflowState`, reconstructed from events rather than appended to a NATS K/V array.

| Python-era design below | Rust platform |
|---|---|
| `noetl_execution_state` NATS K/V bucket for loop state (`exec:{execution_id}:loop:{step_name}`) | Removed. Loop state is part of `WorkflowState` rebuilt via `WorkflowState::from_events` (called from `src/handlers/events.rs`; defined in `orchestrate-core`), cached in-process on the server (`OrchStateCache` in `src/state.rs`) or built off-server on the system worker pool (`NOETL_STATE_BUILDER=offserver` on server and worker, noetl/worker `src/state_builder.rs`). |
| Optimistic-locking `append_loop_result` across server pods | Replaced by event-sourced state reconstruction. The control plane currently runs a single replica; opt-in execution-affinity routing (`NOETL_EXECUTION_AFFINITY=true`, default off, with `NOETL_SHARD_COUNT > 1`, `NOETL_SHARD_INDEX` or `NOETL_SHARD_INDEX_FROM_HOSTNAME`, and `NOETL_PEER_URL_TEMPLATE`) forwards triggers to the owning shard replica (`src/affinity.rs`, `src/sharding.rs`, `src/state.rs`). |
| Server-side shared KV coherence (`NOETL_REPLICA_COHERENCE=nats_kv`) | Removed with internal NATS. `ReplicaCoherence` only accepts `local` (`src/config/app.rs`), and `CoherenceKv` is a no-op shell whose reads always return `KvRead::Unavailable`, keeping `ChainHeads` and `ExecDescriptors` in-process (`src/coherence.rs`, `src/state.rs`). |
| Server env vars `NATS_URL`, `NATS_USER`, `NATS_PASSWORD` | Not read by noetl/server (`src/config/`). On noetl/worker, they remain only on optional or legacy NATS paths such as `nats_object` subscription spools and legacy NATS WAL/materializer modes (`src/config.rs`, `src/spool_runtime.rs`, `src/materializer.rs`, `src/state_builder.rs`). |
| Platform KV buckets (gateway `sessions` and `requests`, plus `ingress_dedupe`) | Hosted on the worker-hosted EHDB KV face (`ehdb_feed::serve_kv`, started when `NOETL_EVENT_BUS_HOST=true` and `NOETL_EVENT_BUS_KV_BIND` are set, requiring `NOETL_EVENT_BUS_WRITER_DIR` and `NOETL_EVENT_BUS_KV_DIR`; noetl/worker `src/worker.rs`, `src/event_bus.rs`), replacing the gateway's former `sessions` and `requests` NATS K/V buckets and also hosting `ingress_dedupe`. |
| Subscription circuit-breaker KV (`noetl_subscription_circuit`) | The only remaining live platform NATS K/V write path in noetl/worker, opened best-effort only for subscriptions with `spool.backend: nats_object` (`src/spool_runtime.rs`). When `NOETL_EHDB_ENABLED` is truthy on a data-plane worker with a configured `local_reference` log, `NOETL_EHDB_KV=shadow` or `primary` mirrors successful NATS K/V puts into EHDB KV while NATS K/V stays authoritative (`src/ehdb/kv.rs`). |

**Loop and execution state.** On the default server-built path (`NOETL_STATE_BUILDER=server`), the server reconstructs `WorkflowState` via `WorkflowState::from_events` using either `NOETL_STATE_BUILD_MODE=event_scan` (default: when a snapshot is present, loads the latest snapshot and scans newer `noetl.event` rows plus a straggler window; when no snapshot exists, performs a full execution-event scan) or `chain_walk` (following `prev_event_id` primary-key links, falling back to `event_scan` on cold heads, empty walks, missing nodes, or non-genesis roots), and accelerates repeat triggers with the in-process `OrchStateCache` (`src/config/app.rs`, `src/state.rs`, `src/handlers/events.rs`). When `NOETL_STATE_BUILDER=offserver` is enabled on both server and worker (with `NOETL_ORCHESTRATE_PLUGIN_DRIVE`, default `true`), state construction moves to the system worker pool; cold descriptors and system executions whose events do not enter the WAL still fall back to the server-built path (`src/handlers/events.rs`). The worker's `state_builder` drains the event WAL configured by `NOETL_STATE_BUILDER_SOURCE` (fail-loud; `ehdb` reads `NOETL_EVENT_BUS_WAL_ADDR`) and caches the ordered event spine keyed by the immutable `(execution_id, head_event_id)` pair, advancing only the new tail when the new head extends the cached chain and otherwise performing a cold rebuild or reporting an incomplete spine (noetl/worker `src/state_builder.rs`, `src/event_bus.rs`).

**Cross-replica coherence and scaling.** The off-server drive edge keeps two per-execution maps in `AppState`: `ChainHeads` (the `prev_event_id` watermark) and `ExecDescriptors` (`catalog_id`, routing metadata, and terminal flag). An earlier JetStream KV backing for those maps (`NOETL_REPLICA_COHERENCE=nats_kv`) was removed along with internal NATS: `ReplicaCoherence` now has only the `Local` variant (`src/config/app.rs`), and `CoherenceKv` is kept as a seam whose `enabled()` is always `false` and whose reads always return `KvRead::Unavailable` so callers use their in-process maps (`src/coherence.rs`, `src/state.rs`). The control plane currently runs a single replica (`src/coherence.rs`). For multi-replica setups, opt-in execution-affinity forwarding (`NOETL_EXECUTION_AFFINITY=true`, default off, with `NOETL_SHARD_COUNT > 1`, `NOETL_SHARD_INDEX` or `NOETL_SHARD_INDEX_FROM_HOSTNAME`, and `NOETL_PEER_URL_TEMPLATE`) routes triggers to the owning shard replica (`src/affinity.rs`, `src/sharding.rs`, `src/state.rs`); without the removed KV backing, executions whose first event landed on a non-owner replica, and ownership handoffs, fall back to the server-built path.

**EHDB KV face and remaining worker NATS K/V path.** The worker-hosted EHDB KV face (`ehdb_feed::serve_kv`) replaces the gateway's former `sessions` and `requests` NATS K/V buckets and also hosts `ingress_dedupe` (`KV_BUCKETS`). It runs on its own `ehdb_l0::KvStore` when the worker hosts the event bus (`NOETL_EVENT_BUS_HOST=true`, which requires `NOETL_EVENT_BUS_WRITER_DIR` at startup) and `NOETL_EVENT_BUS_KV_BIND` is set (which requires `NOETL_EVENT_BUS_KV_DIR` at startup), with a 60-second sweeper reclaiming expired entries (noetl/worker `src/worker.rs`, `src/event_bus.rs`). The only remaining live platform NATS K/V write path in noetl/worker is `noetl_subscription_circuit`, opened best-effort by `SpoolRuntime` for subscriptions using `spool.backend: nats_object` (degrading to in-memory circuit state if opening the bucket fails); `local_disk`, `gcs`, and `s3` spool backends do not open a NATS K/V bucket (noetl/worker `src/spool_runtime.rs`). When `NOETL_EHDB_ENABLED` is truthy, the worker is in a data-plane role, a `local_reference` runtime with a log is configured, and `NOETL_EHDB_KV` is set to `shadow` or `primary` (default `off`), `SpoolRuntime` mirrors the full circuit snapshot into the pod-local reference driver and, when `NOETL_EHDB_TIER_SERVICE_ADDR` is configured, appends digest metadata (bucket, key, SHA-256 digest, and byte length) to the durable shadow store after the NATS K/V `put` succeeds without affecting the NATS K/V write (noetl/worker `src/spool_runtime.rs`, `src/ehdb/kv.rs`, `src/ehdb/tier_shadow.rs`). Although `PRIMARY_SERVE_ACTIVATED` is `true` for the `ehdb::kv` selfcheck seam, `NOETL_EHDB_KV=primary` has no live runtime serve path yet and behaves as shadow mirroring (logging a note) while NATS K/V continues to answer reads (noetl/worker `src/ehdb/kv.rs`). User playbooks targeting an external NATS cluster via the `nats` tool (`noetl/tools`) are tenant data-plane calls and separate from platform state.

## Python-era NATS K/V cache

Every section from here to the end of the page is the
original guide written for the Python-era platform, which was removed in noetl/noetl `25bef859`
(2026-08-30).

NoETL uses NATS JetStream Key-Value (K/V) store for distributed loop state management, enabling horizontal scaling of server pods.

## Overview

Previously, NoETL used an in-memory cache (`_memory_cache`) in `engine.py` to store execution state, including loop iteration results. This approach worked for single-server deployments but prevented horizontal scaling because each server pod maintained its own isolated state.

**NATS K/V Solution:**
- Stores loop state in a distributed NATS JetStream K/V bucket
- Multiple server pods share the same execution state
- Workers can process loop iterations across any available server
- Atomic updates with optimistic locking prevent race conditions

## Architecture

### Components

**Server (engine.py):**
1. On loop initialization: Store initial state in NATS K/V
2. After each step.exit: Append result to NATS K/V
3. On loop completion check: Read iteration count from NATS K/V

**NATS K/V Cache (nats_kv.py):**
- Connects to NATS server at `nats://nats.nats.svc.cluster.local:4222`
- K/V bucket: `noetl_execution_state` (1hr TTL, 1MB max value)
- Key format: `exec:{execution_id}:loop:{step_name}`
- Atomic append with optimistic locking (5 retries, exponential backoff)

### Data Flow

**Architecture:**
```
Server Pod (uvicorn workers 1-N) → NATS K/V
                                      ↓
                    Worker Pods 1-3 (via server API)
```

**Loop Execution:**
```
1. Loop Init:
   Server → NATS K/V: {collection_size: 100, results: [], iterator: "item", mode: "sequential"}

2. Step Exit (each iteration):
   Worker → Server → NATS K/V: append result to results array (atomic)

3. Loop Completion Check:
   Server → NATS K/V: get completed_count = len(results)
   Server: if completed_count < collection_size → create next command

4. Loop Done:
   Server → NATS K/V: mark loop as completed
   Server → NATS K/V: delete execution state (cleanup)
```

## Configuration

**Environment Variables:**

```bash
# NATS server URL (with credentials in manifest ConfigMaps)
NATS_URL=nats://noetl:noetl@nats.nats.svc.cluster.local:4222

# NATS credentials (default: noetl/noetl)
NATS_USER=noetl
NATS_PASSWORD=noetl
```

**Kubernetes ConfigMaps:**
- `ci/manifests/noetl/configmap-server.yaml` - Server NATS config
- `ci/manifests/noetl/configmap-worker.yaml` - Worker NATS config

## API Reference

### NATSKVCache Class

**File:** `noetl/core/cache/nats_kv.py`

**Methods:**

```python
async def connect(nats_url: Optional[str] = None) -> None:
    """Connect to NATS and create/get K/V bucket."""

async def get_loop_state(execution_id: str, step_name: str) -> Optional[dict]:
    """Retrieve loop state for execution/step."""

async def set_loop_state(execution_id: str, step_name: str, state: dict) -> bool:
    """Store complete loop state."""

async def append_loop_result(execution_id: str, step_name: str, result: Any) -> bool:
    """Atomically append result to loop results array (optimistic locking)."""

async def delete_execution_state(execution_id: str) -> bool:
    """Delete all keys for an execution (cleanup)."""
```

### Singleton Instance

```python
from noetl.core.cache import get_nats_cache

nats_cache = await get_nats_cache()
await nats_cache.append_loop_result("123", "fetch_data", {"id": 1})
```

## Integration Points

### Engine.py Changes

**1. Loop Initialization (lines 877-910):**
```python
# Get completed count from NATS K/V (authoritative)
nats_cache = await get_nats_cache()
nats_loop_state = await nats_cache.get_loop_state(str(state.execution_id), step.step)

if nats_loop_state:
    completed_count = len(nats_loop_state.get("results", []))
else:
    # Initialize and store in NATS K/V
    await nats_cache.set_loop_state(state.execution_id, step.step, {...})
```

**2. Result Storage (lines 1132-1150):**
```python
# Add to local state
state.add_loop_result(event.step, result)

# Sync to NATS K/V (distributed)
nats_cache = await get_nats_cache()
await nats_cache.append_loop_result(state.execution_id, event.step, result)
```

**3. Completion Check (lines 1197-1250):**
```python
# Read from NATS K/V for authoritative count
nats_cache = await get_nats_cache()
nats_loop_state = await nats_cache.get_loop_state(state.execution_id, event.step)

if nats_loop_state:
    completed_count = len(nats_loop_state.get("results", []))
    collection_size = nats_loop_state.get("collection_size", 0)
```

## Atomic Updates

### Optimistic Locking

The `append_loop_result()` method uses NATS K/V revision numbers for atomic updates:

```python
async def append_loop_result(self, execution_id: str, step_name: str, result: Any) -> bool:
    max_retries = 5
    for attempt in range(max_retries):
        try:
            # Get current state with revision
            entry = await self._kv.get(key)
            state = json.loads(entry.value.decode('utf-8'))
            
            # Append result
            state["results"].append(result)
            
            # Update with revision check (optimistic lock)
            value = json.dumps(state).encode('utf-8')
            await self._kv.update(key, value, last=entry.revision)
            return True
            
        except Exception as e:
            if "wrong last sequence" in str(e) and attempt < max_retries - 1:
                await asyncio.sleep(0.01 * (attempt + 1))  # Exponential backoff
                continue
            return False
```

**Retry Strategy:**
- 5 attempts maximum
- Exponential backoff: 10ms, 20ms, 30ms, 40ms, 50ms
- Handles concurrent updates from multiple server pods

## Scaling

### Server Scaling (Uvicorn Workers)

The server uses uvicorn with multiple worker processes (not Kubernetes replicas):

```yaml
# ci/manifests/noetl/configmap-server.yaml
NOETL_SERVER_WORKERS: "4"  # Uvicorn worker processes
```

**Server Architecture:**
- Single Kubernetes pod (1 replica)
- Multiple uvicorn workers inside the pod
- Shared NATS K/V state across uvicorn workers

### Worker Scaling (Kubernetes Pods)

Scale worker pods horizontally for distributed execution:

```yaml
# k8s/worker-deployment.yaml
spec:
  replicas: 3  # Multiple worker pods
```

**Benefits:**
- Load balancing across worker instances
- High availability (failover)
- Workers subscribe to NATS for command notifications
- Query server API for command details

## Testing

### Validate NATS K/V Integration

```bash
# Deploy full environment with NATS
noetl run automation/setup/bootstrap.yaml

# Test loop execution (http_to_postgres_iterator)
noetl run automation/test/http-to-postgres-iterator.yaml --set action=full

# Check NATS K/V bucket
kubectl exec -it nats-0 -n nats -- nats kv ls
kubectl exec -it nats-0 -n nats -- nats kv get noetl_execution_state
```

### Multi-Worker Testing

```bash
# Scale workers to 3 pods
kubectl scale deployment noetl-worker --replicas=3

# Verify worker pods are running
kubectl get pods -n noetl -l app=noetl-worker

# Run loop test and verify distributed execution
noetl run automation/test/regression.yaml --set action=full
```

## Performance

### Metrics

**Before (in-memory cache):**
- Single server pod only
- No horizontal scaling
- 360ms+ per iteration (with database queries)

**After (NATS K/V):**
- Horizontal scaling with multiple server pods
- ~10-50ms per NATS K/V operation
- Atomic updates with retry logic

### Optimization

**Collection Rendering:**
- Render collection once during initialization
- Store `collection_size` in NATS K/V (not full collection)
- Reduces template rendering overhead

**Result Count:**
- Use `len(results)` instead of database COUNT(*) queries
- Eliminates 360ms+ database roundtrip per iteration

## Cleanup

Loop state is automatically cleaned up:

**TTL-based:**
- NATS K/V bucket has 1-hour TTL
- Expired keys automatically deleted by NATS

**Manual cleanup:**
```python
nats_cache = await get_nats_cache()
await nats_cache.delete_execution_state(execution_id)
```

Cleanup happens on:
- Execution COMPLETED event
- Execution FAILED event
- Manual cleanup (optional)

## Migration Notes

### Removing In-Memory Cache

Future task: Remove `_memory_cache` from `engine.py` (line 325):

```python
# BEFORE
_memory_cache: dict[str, ExecutionState] = {}

# AFTER (to be implemented)
# Cache removed - use NATS K/V only
```

**Impact:**
- Server becomes fully stateless
- All state reconstructed from events + NATS K/V
- Enables true horizontal scaling

### Backward Compatibility

The current implementation maintains local cache as fallback:

```python
if nats_loop_state:
    # Use NATS K/V (authoritative)
    completed_count = len(nats_loop_state.get("results", []))
else:
    # Fallback to local cache
    loop_state = state.loop_state.get(step.step)
    completed_count = len(loop_state.get("results", []))
```

This ensures gradual migration without breaking existing executions.

## See Also

- [Iterator Feature](/docs/reference/iterator)
- [NATS JetStream Documentation](https://docs.nats.io/nats-concepts/jetstream)
- [Observability Services](/docs/reference/observability_services)
