---
sidebar_position: 25
---

# Execution Cancellation

:::caution[Python-era implementation record]
The sections from [Python-era execution cancellation](#python-era-execution-cancellation) to the end of the
page describe the Python-era cancellation API (`execution.cancelled` event, `reason`/`cascade` request
fields, `cancelled_executions` response) and worker `/cancellation-check` polling. The Python platform was
removed in noetl/noetl `25bef859` (2026-08-30). [Execution cancellation on the Rust platform](#execution-cancellation-on-the-rust-platform)
describes how the current Rust server, worker, and CLI handle execution cancellation.
:::

## Execution cancellation on the Rust platform

Checked on 2026-12-21 against noetl/server v4.11.3 (`5379ba34`), noetl/worker v7.1.0 (`5413924`), and noetl/cli v9.27.0 (`beb1a9f`). File paths below are in noetl/server unless another repository is named.

`POST /api/executions/{execution_id}/cancel` and `GET /api/executions/{execution_id}/cancellation-check` remain active on the Rust server, but the request/response payloads, emitted event type, cascade behavior, and worker enforcement differ from the Python-era design below.

| Python-era design below | Rust platform |
|---|---|
| `POST /api/executions/{execution_id}/cancel` accepts `{"reason", "cascade"}`, returns `cancelled_executions`, and returns an error body with `"status": "error"` (the CLI expected HTTP `400`) if already terminal | `handlers::executions::cancel` (`src/handlers/executions.rs`) takes only the path `execution_id` (no JSON body extractor; `reason` and `cascade` are ignored) and returns `{"execution_id": <i64>, "status": "cancelled", "message": "Execution cancellation requested"}`. `ExecutionService::cancel` checks `ExecutionService::get_status` first: an unknown execution — or, under publish-only ingest, a newly started execution whose initial event has not yet materialized in `noetl.event` — returns HTTP `404` (`{"error": "Execution not found: <id>", "status": 404}`), and an execution whose computed status is `COMPLETED`, `FAILED`, or `CANCELLED` returns `AppError::Validation` — HTTP `422 Unprocessable Entity` with `{"error": "Cannot cancel execution in <STATE> state", "status": 422}` (`src/services/execution.rs`, `src/error.rs`). Because `get_status` computes status heuristically from `noetl.event`, with an in-flight-command cross-check against `noetl.command` (any step event with status `FAILED` — or, with `NOETL_EXECUTION_STATUS_FROM_STEPS`, `failed`/`error` — yields `FAILED`; zero in-flight commands after all started steps finish yields `COMPLETED`), a still-running execution that recorded a failed step (for example before retry or error routing) or is momentarily between steps can also receive HTTP `422`. |
| Cascade cancellation (`cascade: true` / `--cascade`) via recursive `parent_execution_id` query | Not implemented on the Rust server. `ExecutionService::cancel` (`src/services/execution.rs`) cancels only the single requested `execution_id`. |
| Emits `execution.cancelled` via direct SQL `INSERT` | `ExecutionService::cancel` (`src/services/execution.rs`) writes `playbook_cancelled` (`CANCEL_API_EVENT_TYPE` in `src/db/queries/event.rs`) with status `CANCELLED` and `node_name = "playbook"` through `emit_event` (`src/handlers/event_write.rs`). `emit_event` performs a synchronous Postgres `INSERT` when `NOETL_EVENT_INGEST_PUBLISH_ONLY` (default `false`) is off — and also falls back to synchronous `INSERT` for system executions or when no usable event-bus transport is configured — and publishes to the event bus for the materializer otherwise. |
| `GET /api/executions/{execution_id}/cancellation-check` returns `status`, `event_type`, `cancelled`, `completed`, `failed` | Implemented (`handlers::executions::cancellation_check` in `src/handlers/executions.rs`), returning `{"execution_id": <i64>, "is_cancelled": <bool>}` by checking `CANCELLED_EVENT_TYPES` via `ExecutionService::is_cancelled` (returning HTTP `200` with `is_cancelled: false` for unknown IDs). |
| Workers poll `/cancellation-check` before and after claiming and emit `command.cancelled` | Rust workers do not call `/cancellation-check` and do not emit `command.cancelled` (`noetl/worker`). Instead, the server enforces cancellation at claim time in `POST /api/commands/{event_id}/claim` (`handlers::events::claim_command` in `src/handlers/events.rs`), rejecting claims for executions with any `CANCELLED_EVENT_TYPES` row in `noetl.event` with HTTP `409 Conflict` (`"Execution has been cancelled"`). The worker maps `409 Conflict` to `ClaimResult::AlreadyClaimed` / `ClaimOutcome::AlreadyClaimed`, logs `"Command already claimed by another worker"` at debug level, and acks the notification without running the command (`noetl/worker` `src/client/control_plane.rs`, `src/dispatch.rs`, `src/worker.rs`). In-flight commands already claimed still run to completion; under `NOETL_EVENT_INGEST_PUBLISH_ONLY`, `cancel` returns once `playbook_cancelled` is published, so until the materializer writes the row, queued claims and `/cancellation-check` (both querying `noetl.event`) do not observe the cancellation, and a duplicate `cancel` passes `get_status` and returns `200` while `emit_events` suppresses the duplicate terminal row on the same replica via the in-memory `FinalizedGuard` (8,192 entries; `src/handlers/event_write.rs`, `src/state.rs`). |
| Orchestration stops only when workers skip commands | `emit_event` immediately marks the in-process execution descriptor terminal (`state.exec_descriptors.mark_terminal` in `src/handlers/event_write.rs`), halting future stateless off-server drive dispatches (an off-server drive already in flight can still apply its result if it returns after the cancel; `src/handlers/events.rs`). Server-built orchestration stops on the next trigger or reconciliation pass once `playbook_cancelled` is readable in `noetl.event` and applied by `WorkflowState::apply_event` (`orchestrate-core/src/state.rs`), which evicts the cached slot before evaluation (`src/handlers/events.rs`; `orchestrate-core/src/orchestrator.rs` also defensively returns a no-op if invoked with terminal state). Worker-side state builders and materializers also treat `playbook_cancelled` and `playbook.cancelled` as terminal for cache/index lifecycle (`noetl/worker` `src/state_builder.rs`, `src/state_materializer.rs`). `execution_wait::notify_written` (`src/execution_wait.rs`) wakes direct `GET /api/executions/{execution_id}/wait` callers when `NOETL_EXECUTION_WAIT` is enabled on the server (default `false`); using `/wait` for worker-driven `kind: playbook` waiting (instead of polling) requires `NOETL_EXECUTION_WAIT` on both server and worker, and parked-parent resolution (`src/services/await_park.rs`, which resumes the parent step with `call.error` and `command.failed` when a parked child is cancelled) requires `NOETL_PLAYBOOK_AWAIT_PARK=true` on both server and worker (default `false`; `src/config/app.rs`, `noetl/worker` `Cargo.toml`). When `NOETL_MCP_SERVER=true`, MCP callers can also request cancellation via `noetl.execution.cancel` (`src/handlers/mcp_server.rs`, intended for `mode: async` tools), which calls `ExecutionService::cancel` and returns an MCP tool-result payload whose `structuredContent` (and serialized text content) is `{"execution_id": "<id>", "status": "cancel_requested"}` (or `isError: true` with the error message on failure). |
| `noetl cancel <id> [--reason ...] [--cascade] [--json]` prints `cancelled_executions` count and treats HTTP `400` as a warning | `noetl cancel` (`noetl/cli` `src/lib.rs`, `cancel_execution`) still accepts `--reason`, `--cascade`, and `--json`, posting a JSON body with `cascade` (and `reason` when `--reason` is supplied) to `POST /api/executions/{execution_id}/cancel`. Because the Rust server ignores those request fields, omits `cancelled_executions`, and returns HTTP `422` (not `400`) on already-terminal executions, `noetl cancel` prints `Cancelled: 0 execution(s)` in its text summary (and any printed `Reason:` line is only a local echo of `--reason`, not persisted by the server); on HTTP `404` or `422`, it prints the error to stderr (nothing to stdout even with `--json`) and exits with code `1`. |
| Monitoring SQL queries `event_type = 'execution.cancelled'` and `context->>'reason'` | Queries filtering only on `event_type = 'execution.cancelled'` miss Rust cancel-API rows because `ExecutionService::cancel` writes `playbook_cancelled` with `context = NULL` (no `reason` is persisted). Query `event_type IN ('playbook_cancelled', 'playbook.cancelled', 'execution.cancelled')` instead (`src/db/queries/event.rs`, `src/services/execution.rs`). |

**Event spellings and reconciliation.** `ExecutionService::get_status`, `ExecutionService::is_cancelled`, `db::queries::event::is_execution_cancelled`, `handlers::events::claim_command`, and `handlers::orphan_sweep` match all three spellings (`playbook_cancelled`, `playbook.cancelled`, `execution.cancelled`) via `CANCELLED_EVENT_TYPES` (`src/db/queries/event.rs`, `src/services/execution.rs`, `src/handlers/events.rs`, `src/handlers/orphan_sweep.rs`). `ExecutionService::list` and `determine_status` (`src/services/execution.rs`) match the same three spellings literally. `WorkflowState::apply_event` (`orchestrate-core/src/state.rs`) transitions `ExecutionState` to `Cancelled` on `playbook_cancelled` and `playbook.cancelled`, `src/services/replay.rs` sets the replay projection status string to `"CANCELLED"` on those two spellings, and `execution_wait::is_terminal_event` (`src/execution_wait.rs`) recognizes all four spellings (`playbook.cancelled`, `playbook_cancelled`, `execution.cancelled`, `execution_cancelled`).

## Python-era execution cancellation

Every section from here to the end of the page is the
original guide written for the Python-era platform, which was removed in noetl/noetl `25bef859`
(2026-08-30).

NoETL provides the ability to cancel running executions. This is useful for terminating runaway workflows, stopping infinite loops, or aborting executions that are no longer needed.

## Overview

The cancellation system works by:

1. Creating an `execution.cancelled` event in the event table
2. Workers checking for cancellation before executing commands
3. Optionally cascading cancellation to child executions (sub-playbooks)

## CLI Usage

### Cancel an Execution

```bash
# Basic cancellation
noetl cancel <execution_id>

# With a reason
noetl cancel 543857931469455628 --reason "Detected infinite loop"

# Cascade to child executions (sub-playbooks)
noetl cancel 543857931469455628 --cascade

# JSON output
noetl cancel 543857931469455628 --json
```

### Example Output

```
============================================================
Execution: 543857931469455628
Status:    CANCELLED
Cancelled: 1 execution(s)
Message:   Cancelled 1 execution(s)
Reason:    Detected infinite loop
============================================================
```

### With Cascade

When an execution has spawned sub-playbooks (child executions), use `--cascade` to cancel all of them:

```bash
noetl cancel 543857931469455628 --cascade
```

Output:
```
============================================================
Execution: 543857931469455628
Status:    CANCELLED
Cancelled: 3 execution(s)
Message:   Cancelled 3 execution(s)

Cancelled executions:
  - 543857931469455628
  - 543857932012345678
  - 543857933098765432
============================================================
```

## API Endpoints

### Cancel Execution

**Endpoint:** `POST /api/executions/{execution_id}/cancel`

**Request Body:**
```json
{
  "reason": "Optional cancellation reason",
  "cascade": true
}
```

**Response:**
```json
{
  "status": "cancelled",
  "execution_id": "543857931469455628",
  "cancelled_executions": [
    "543857931469455628"
  ],
  "message": "Cancelled 1 execution(s)"
}
```

**Error Response (already completed):**
```json
{
  "status": "error",
  "execution_id": "543857931469455628",
  "cancelled_executions": [],
  "message": "Execution 543857931469455628 is already COMPLETED"
}
```

### Check Cancellation Status

Workers use this endpoint to check if an execution has been cancelled before executing commands.

**Endpoint:** `GET /api/executions/{execution_id}/cancellation-check`

**Response:**
```json
{
  "execution_id": "543857931469455628",
  "status": "CANCELLED",
  "event_type": "execution.cancelled",
  "cancelled": true,
  "completed": false,
  "failed": false
}
```

## How It Works

### Event-Driven Cancellation

1. When you call the cancel endpoint, NoETL creates an `execution.cancelled` event:
   ```sql
   INSERT INTO noetl.event (event_type, status, ...)
   VALUES ('execution.cancelled', 'CANCELLED', ...);
   ```

2. Workers periodically check for cancellation by querying this endpoint before executing commands.

3. If cancelled, workers emit a `command.cancelled` event and skip execution.

### Cascade Cancellation

When `cascade: true` is specified:

1. The server finds all child executions using `parent_execution_id`:
   ```sql
   WITH RECURSIVE children AS (
     SELECT execution_id FROM noetl.event WHERE execution_id = <id>
     UNION ALL
     SELECT e.execution_id
     FROM noetl.event e
     JOIN children c ON e.parent_execution_id = c.execution_id
   )
   SELECT DISTINCT execution_id FROM children;
   ```

2. Creates `execution.cancelled` events for all found executions.

### Worker Behavior

Workers check for cancellation at two points:

1. **Before claiming**: Checks if execution is cancelled before attempting to claim a command
2. **After claiming**: Checks again after successfully claiming (in case cancellation happened during claim)

If cancelled, the worker:
- Logs the cancellation
- Emits a `command.cancelled` event
- Skips execution of the command

## Use Cases

### 1. Stopping Infinite Loops

If a playbook has a bug causing an infinite loop:

```bash
# Identify the runaway execution
noetl status <execution_id>

# Cancel it
noetl cancel <execution_id> --reason "Infinite loop detected"
```

### 2. Aborting Long-Running Jobs

For long-running data processing jobs that are no longer needed:

```bash
noetl cancel <execution_id> --reason "Data already processed by another job"
```

### 3. Cancelling Hierarchical Workflows

For workflows that spawn multiple sub-playbooks:

```bash
# Cancel parent and all children
noetl cancel <parent_execution_id> --cascade
```

### 4. Emergency Stop

In production, you can cancel executions via the API:

```bash
curl -X POST "http://localhost:8082/api/executions/543857931469455628/cancel" \
  -H "Content-Type: application/json" \
  -d '{"reason": "Emergency stop", "cascade": true}'
```

### 5. Batch Cleanup of Stale Executions

When multiple executions become stale (e.g., after server restart or worker crashes), you can cancel them in a batch using a shell loop:

```bash
# Cancel multiple stale executions
for id in 543861711535604109 543857931469455628 543857817971589380 543853604759666866; do
  echo "Cancelling $id..."
  noetl cancel $id --reason "Cleanup stale execution" 2>/dev/null || echo "  (already cancelled or completed)"
done
```

Example output:
```
Cancelling 543861711535604109...

============================================================
Execution: 543861711535604109
Status:    CANCELLED
Cancelled: 1 execution(s)
Message:   Cancelled 1 execution(s)
Reason:    Cleanup stale execution
============================================================

Cancelling 543857931469455628...
  (already cancelled or completed)
```

You can also query for stale executions first and then cancel them:

```bash
# Find executions stuck in RUNNING/INITIALIZED for more than 10 minutes
noetl query "SELECT DISTINCT execution_id 
             FROM noetl.event 
             WHERE status IN ('RUNNING', 'INITIALIZED') 
               AND created_at < NOW() - INTERVAL '10 minutes'
             ORDER BY execution_id DESC"
```

## Limitations

1. **Not Instantaneous**: Workers check for cancellation periodically. A command already in progress will complete before the worker checks again.

2. **Event-Based**: Cancellation is recorded as an event. The execution state is derived from events, so cancellation takes effect when the next command is about to be processed.

3. **No Rollback**: Cancellation stops future commands but does not roll back already completed steps.

## Monitoring Cancelled Executions

Query cancelled executions:

```bash
noetl query "SELECT execution_id, created_at, context->>'reason' as reason 
             FROM noetl.event 
             WHERE event_type = 'execution.cancelled' 
             ORDER BY created_at DESC 
             LIMIT 10"
```

## Related Commands

- `noetl status <execution_id>` - Check execution status
- `noetl query` - Query event table directly
