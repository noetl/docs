# Cursor-driven loops — design proposal

:::caution[Python-era design proposal]
The sections from [Python-era design proposal](#python-era-design-proposal) to the end of the
page are the original design proposal for cursor-driven loops. They describe the Python
runtime: the proposal was written for it and later implemented on it. The Python platform was
removed in noetl/noetl `25bef859` (2026-08-30). [How the design landed on the Rust
platform](#how-the-design-landed-on-the-rust-platform) compares the proposal with the current
Rust server and worker, and [Cursor loops on the Rust
platform](./noetl_cursor_loop_implementation.md#cursor-loops-on-the-rust-platform) describes
the current runtime in full.
:::

## How the design landed on the Rust platform

Checked on 2026-12-19 against noetl/server v4.11.0 (`5562880`) and noetl/worker v7.0.12
(`a481d83`), with the postgres tool result shape checked in noetl/tools v6.4.2 (`ddb6bc9`, pinned
by worker v7.0.12) and v6.6.0 (`293bdd1`); `src/tools/postgres.rs` is unchanged across those
versions. The cursor-loop code is also unchanged since server v4.10.4 (`58e5e8a`), the
version checked by the companion implementation page. File paths below are in noetl/server
unless noetl/worker is named. For how cursor frames fit the wider event-sourced runtime,
see [Event-Sourced Runtime Implementation Status](./event_sourced_runtime_status.md#cursor-loops-and-frames-on-the-rust-platform).

The DSL this proposal introduced shipped: a step can use `loop.cursor` with
`loop.spec.mode: cursor`, and `loop.cursor` takes `kind`, `auth` and `claim`, with
`loop.iterator` naming the claimed row (`orchestrate-core/src/playbook.rs`,
`orchestrate-core/src/parse.rs`). The runtime did not follow the proposal's worker-pool
design. Instead of `max_in_flight` long-lived workers that each loop over
`claim → body → claim`, the server's orchestrator drives the loop: it issues one claim
command at a time, fans the step body out over the rows that claim returned, and claims the
next frame when the body commands of the current frame have completed, until a claim returns
no rows (`orchestrate-core/src/orchestrator.rs`).

| Proposal (historical sections below) | Rust platform |
|---|---|
| *Status: draft — seeking review before implementation* | Cursor loops are implemented, but not as this proposal describes. |
| The engine dispatches `max_in_flight` worker commands, and each worker loops `claim → task chain → claim` inside the worker until its claim returns zero rows. | The orchestrator issues each claim and each body command separately, and each runs as an ordinary tool command on a worker. `loop.spec.max_in_flight` is parsed but ignored; playbook validation warns that it does not bound fan-out and points cursor loops to `loop.spec.frame.row_concurrency` (`orchestrate-core/src/parse.rs`). |
| One row per claim (`LIMIT 1` in the example). | A claim returns a frame of rows. `loop.spec.frame.max_rows` is injected into the claim render context as `__frame_max_rows` and caps the claim only if the claim SQL uses it, for example `LIMIT {{ __frame_max_rows }}` (`orchestrate-core/src/commands.rs`). At most `row_concurrency` body commands of a frame are in flight at once. `max_rows` and `row_concurrency` both default to 1 and are floored at 1 (`orchestrate-core/src/orchestrator.rs`). Both may be templates, resolved once when the loop is entered (noetl/server#617). |
| The engine assigns each worker a `__worker_slot_id`, used in the example claim as `worker_id = %(__worker_slot_id)s`. | No server, worker or tools code assigns worker slots or defines `__worker_slot_id`. The `worker_slot_id` expression indexes on `noetl.frame` and `noetl.command` in `db/ddl/postgres/schema_ddl.sql` are unused: no code writes a `worker_slot_id` key. The worker copies the frame index into its render context as `__cursor_frame` and, for body commands, the row index as `__cursor_row`, and uses them to build the logical URI of an oversized result (noetl/worker `src/dispatch.rs`, `src/executor/command.rs`). |
| The claimed row is exposed as `iter.<iterator>.*`. | The row is bound as `iter.<iterator>` and also at the top level under the iterator name. `iter._index` is the row's zero-based position in the frame and `iter._total` is the number of rows in that frame (`orchestrate-core/src/commands.rs`). |
| The claim statement returns the columns the body needs. | The orchestrator reads the claim's `RETURNING` rows from the result's `rows` array on the claim's `call.done` (`orchestrate-core/src/state.rs`). The postgres tool returns `rows` (noetl/tools `src/tools/postgres.rs`). A claim result with no inline `rows` array is resolved from the result store if it was stored by reference; if that fails, or the result still has no `rows` array, the frame is read as empty and the loop drains (`orchestrate-core/src/state.rs`, `src/handlers/events.rs`). |
| `iterator: patient` written inside `loop.cursor` (see the example below). | `iterator` is a field of `loop`, and it is required. Put inside `loop.cursor`, it is an unknown key there, and the step's `loop` lacks the required `iterator` field, so the playbook fails to parse with a missing-field error when it is executed or validated (`orchestrate-core/src/playbook.rs`, `orchestrate-core/src/parse.rs`). Write `iterator` directly under `loop`. |
| A Python `CursorDriver` registry (`noetl.core.cursor_drivers`) with `PostgresCursorDriver` as the first driver, open to MySQL, Snowflake, Redis, NATS and S3 drivers. | There is no driver registry. The claim is the playbook's own SQL, run as the tool named by `loop.cursor.kind`, which defaults to `postgres` (`orchestrate-core/src/playbook.rs`). |
| `loop.done` fires when all dispatched workers have emitted `call.done`; the aggregated result is the sum of their `processed` counts. | A claim that returns no rows drains the loop. The orchestrator marks the step completed and emits a `step.exit` whose context carries `__cursor_drained: true`. The step's `next` arcs are then evaluated with `event.name` set to `loop.done`, so the example's `when: '{{ event.name == "loop.done" }}'` arc still works (`orchestrate-core/src/orchestrator.rs`). |
| A per-item `cursor.item.done` event and an optional `loop.aggregate`. | Neither exists in the Rust server or worker. Each body row runs as an ordinary tool command and records its own command events. |
| Resilience: an engine reclaim hook or timer, and workers that check `execution_state == 'cancelling'` between iterations and exit. | The frame fields `lease_seconds`, `heartbeat_seconds`, `max_seconds`, `max_bytes` and `process` are advisory only; reclaiming stale rows is left to the claim SQL (`orchestrate-core/src/parse.rs`). After an execution is cancelled, the server no longer hands its queued commands to workers, and the orchestrator stops driving it (`src/handlers/events.rs`). No worker loops over items, so there is no between-iteration check. A failed claim or body command never counts as completed, so its frame never finishes and no further claim is issued. The execution may end with `playbook.failed`, possibly while sibling rows are still running on workers, or it may stall. See step 6 of [How a cursor loop runs](./noetl_cursor_loop_implementation.md#how-a-cursor-loop-runs). |
| Mixing `loop.in` and `loop.cursor` is rejected. | `loop.spec.mode: cursor` requires a `loop.cursor` block, but the parser does not reject a `loop.in` that is also present. In the other direction, a `loop.cursor` block without `loop.spec.mode: cursor` does not make a cursor loop: the mode defaults to `sequential`, so the step is a collection loop and still requires `loop.in` (`orchestrate-core/src/playbook.rs`, `orchestrate-core/src/parse.rs`). |

A cursor loop cannot be the initial `start` step. The server's initial dispatch treats a
`loop:` on `start` as a collection loop and requires `loop.in` to resolve to a JSON array, so a
cursor loop there (which has no `loop.in`) fails with "start step loop.in must resolve to a JSON array, got: null"
(`src/handlers/execute.rs`). Put the cursor loop on a step that another step routes to.

As written, the example below does not run on the Rust platform. It is abbreviated (its `...` lines
stand for omitted content), and its `iterator: patient` sits inside `loop.cursor`, so the step's
`loop` lacks the required `iterator` field and the playbook fails to parse when it is executed or
validated. Move `iterator` directly under `loop`. Even then, its claim assigns `%(__worker_slot_id)s`,
which nothing supplies. Both the server and the postgres tool render only Jinja (`{{ ... }}`), and
the claim command passes no `params`, so the psycopg-style `%(name)s` placeholder reaches PostgreSQL
unchanged and the claim fails with a syntax error. Its `max_in_flight: 100` is also ignored
(playbook validation warns about it; execution does not). Without a `loop.spec.frame`, body rows run one
at a time, and the example's `LIMIT 1` claims one row per frame. For concurrency, set
`loop.spec.frame.max_rows` and use `LIMIT {{ __frame_max_rows }}` in the claim, and set
`loop.spec.frame.row_concurrency`.

## Python-era design proposal

Every section from here to the end of the page is the original proposal, written for the
Python platform, which was removed in noetl/noetl `25bef859` (2026-08-30).

*Status: draft — seeking review before implementation*

## Motivation

The current `step.loop` primitive materializes a collection up-front
(`loop.in: '{{ some_query.rows }}'`), stores it in NATS KV, and drives
iteration through engine-side CAS bookkeeping:

- `claim_next_loop_indices` atomically claims `max_in_flight` indices per
  call, using NATS CAS for `scheduled_count` / `completed_count`.
- Each iteration emits a full terminal batch (`command.issued`,
  `command.claimed`, `command.started`, `step.enter`, `call.done`,
  `step.exit`, `command.completed`) plus 3 envelope events (`batch.accepted`
  / `batch.processing` / `batch.completed`).

This has produced several classes of stall in the PFT flow test:

1. **CAS exhaustion** (`max_retries=5` before bump): concurrent `call.done`
   handlers race to increment `scheduled_count`, losers return `[]` and
   dispatch stalls at `scheduled_count < collection_size` with a handful of
   tail items never issued.
2. **Reference-only collections**: when the collection source is
   externalized to TempStore, replay-time re-render fails StrictUndefined
   and `set:` mutations get clobbered with literal `"{{ ... }}"` strings.
3. **Event amplification**: ~13–16 events per iteration (7 real + ~3
   envelope per emission × ~3 emissions per iteration).  A 10 000-item loop
   generates 150 000+ events.
4. **Collection materialization overhead**: the entire collection is
   serialized to a NATS KV blob at loop-start; for 1 000 patient rows that
   is a meaningful write even before any work happens.
5. **Tail-repair must back-fill**: the engine keeps special-case logic
   (`_find_missing_loop_iteration_indices`, `_TASKSEQ_LOOP_REPAIR_THRESHOLD`)
   to re-issue iterations that never completed — a symptom, not a cure.

All five issues are consequences of driving a distributed work queue
through an engine-side counter instead of letting the work queue itself be
the source of truth.

## Proposal

Keep the `step.loop` container.  Add a new **source** alongside the
existing `loop.in` collection source: `loop.cursor`.

A cursor-driven loop is a pull-model worker pool:

- The engine dispatches `N` worker commands (N = `loop.spec.max_in_flight`,
  aka the concurrency knob).
- Each worker command runs a new runtime contract: it executes the
  cursor's `claim` statement against the cursor's `auth` target, processes
  the returned row through the step's task chain, then **loops back** and
  claims the next row.  A worker exits (emits `call.done`) when its claim
  returns zero rows.
- Step-level `loop.done` fires when *all* N workers have exited.  No
  collection, no `scheduled_count`, no tail-repair.

Because the cursor is explicit, the same primitive works for any source
that can atomically return a single row:

```yaml
loop:
  cursor:
    kind: postgres     # plus: mysql, snowflake, clickhouse, redis, nats_stream…
    auth: pg_k8s
    # any SQL that atomically claims one row and returns the columns the
    # iteration body needs.  `UPDATE ... FOR UPDATE SKIP LOCKED RETURNING`
    # is the typical postgres shape.
    claim: |
      WITH candidate AS (
        SELECT patient_id, facility_mapping_id
        FROM public.pft_test_patient_work_queue
        WHERE execution_id = '{{ execution_id }}'
          AND facility_mapping_id = (SELECT facility_mapping_id FROM public.pft_test_facilities WHERE active = TRUE ORDER BY facility_mapping_id LIMIT 1)
          AND data_type = 'assessments'
          AND status = 'pending'
        ORDER BY patient_id
        FOR UPDATE SKIP LOCKED
        LIMIT 1
      )
      UPDATE public.pft_test_patient_work_queue q
      SET status = 'claimed',
          worker_id = %(__worker_slot_id)s,
          claimed_at = NOW(),
          attempt_count = q.attempt_count + 1
      FROM candidate c
      WHERE q.execution_id = '{{ execution_id }}'
        AND q.facility_mapping_id = c.facility_mapping_id
        AND q.data_type = 'assessments'
        AND q.patient_id = c.patient_id
      RETURNING q.patient_id, q.facility_mapping_id;
    iterator: patient           # exposed as iter.patient.*
  spec:
    mode: cursor                # new mode; exclusive-to-cursor loops only
    max_in_flight: 100          # concurrency: number of worker slots
tool:
  # existing task-sequence chain — unchanged contract
  - name: fetch
    kind: http
    url: '{{ api_url }}/api/v1/patient/assessments'
    params:
      patientId: '{{ iter.patient.patient_id }}'
    ...
  - name: save
    kind: postgres
    command: |
      INSERT INTO public.pft_test_patient_assessments ...
      UPDATE public.pft_test_patient_work_queue SET status='done' ...
next:
  arcs:
    - step: mark_assessments_done
      when: '{{ event.name == "loop.done" }}'
```

### Runtime contract

Engine (per step dispatch):

1. Validate `loop.cursor` spec: `kind`, `auth`, `claim`, `iterator`.
2. Dispatch `max_in_flight` worker commands in parallel, each with a
   unique `__worker_slot_id` (engine-assigned snowflake).
3. Do **not** render the loop collection; do **not** write loop state to
   NATS KV; do **not** use `claim_next_loop_indices`.

Worker (per worker command):

1. Receive the command; open the cursor connection (`auth` → connection
   pool, same lookup as the postgres tool today).
2. Inside a single worker process loop (not engine loop):
   1. Execute `claim` in its own transaction.  Use `autocommit` per
      iteration so the row-claim commits immediately and other workers
      see it.
   2. If the claim returns zero rows → commit, close connection, emit one
      terminal `call.done` with `{status: "ok", processed: <N>}`.  Done.
   3. Otherwise, render the task chain with `iter.<iterator> = row`.
      Execute the chain as today.
   4. Emit a lightweight per-item event (see event model below).
   5. Go to step 2.1.

Engine (collecting results):

- Count worker `call.done` events per step/epoch.  When the count equals
  the dispatched worker count, fire `loop.done`.
- Aggregated result = `sum(processed)` across workers, plus optional
  per-item sampled results if the step requests them (`loop.aggregate`).

### Event model

One `command.*` + one `call.done` per **worker**, not per item.  Per-item
observability comes from a new low-cost event type:

- `cursor.item.done` (informative-only, not actionable) with
  `{worker_slot_id, iteration_index_in_worker, item_key, duration_ms,
  outcome}` — batched through the existing `events.batch` pipe.

For a 1 000-item loop with concurrency 100:

- Old model: ~9 000 real events + ~27 000 envelope events = ~36 000 events.
- New model: ~900 real events (100 workers × 9 events) + 1 000
  informative `cursor.item.done` + ~1 500 envelope = ~3 400 events.
  **~10× reduction**.

### Why drivers and not just SQL?

`kind: postgres` is the first driver; its claim uses
`FOR UPDATE SKIP LOCKED`.  The same primitive needs to work for other
systems whose claim semantics differ:

- **MySQL 8+**: same pattern (`SELECT ... FOR UPDATE SKIP LOCKED` is
  supported).
- **Snowflake / BigQuery / ClickHouse**: no row-level skip-locked; the
  driver needs an advisory-lock or merge-based claim (`MERGE INTO ... WHEN
  NOT MATCHED`).  Driver hides that detail.
- **Redis streams / NATS JetStream consumer**: the claim is
  `XREADGROUP` / `consumer.next()`; the driver maps that to the engine's
  "row or nothing" contract.
- **S3 bucket listing**: `kind: s3_prefix`, claim pulls one object key
  into a "claimed" prefix via copy+delete.

The driver registry lives alongside the existing tool-kind registry
(`noetl/tools/postgres`, `noetl/tools/http`, …).  A driver implements:

```python
class CursorDriver(Protocol):
    def open(self, auth: Credential, spec: dict) -> CursorHandle: ...
    def claim(self, handle: CursorHandle, ctx: dict) -> Optional[dict]: ...
    def close(self, handle: CursorHandle) -> None: ...
```

No engine change per new driver — just a registry entry.

### Resilience

- **Worker crash mid-item**: the claim SQL sets `status='claimed'` and
  `claimed_at=NOW()`.  A separate `reclaim` hook (optional on the cursor
  spec, default provided for postgres) resets claims older than
  `reclaim_after` back to `pending`.  One reclaim job per execution runs
  on a timer in the engine — or, simpler, the `claim` CTE itself reclaims
  stale rows as part of its own prelude.  The PFT playbook already has
  this shape in `load_patients_for_X`.

- **Poison rows**: `attempt_count` is incremented on every claim.  The
  claim statement can `WHERE attempt_count < max_attempts`; failures past
  that threshold flip to `dead_letter` and the worker skips them.

- **Graceful shutdown**: workers check `execution_state == 'cancelling'`
  between iterations and exit cleanly.

### Migration path for the PFT playbook

The PFT flow's five `fetch_X` steps + five `load_patients_for_X` steps +
five `mark_X_done` steps collapse to **five** cursor-loop steps.
`wait_for_all_barriers` becomes unnecessary because each `fetch_X`'s
`loop.done` fires only when the work queue is fully drained (the claim
returns zero).

Before:

```
claim_patients_for_X (500-row claim)
  ↓
fetch_X (task_sequence, max_in_flight=100)
  ↓ loop.done
load_patients_for_X (checks remaining_count via reclaim + count)
  ↓ arcs: remaining>0 → claim, remaining==0 → mark
mark_X_done (CTE: data_check + reclaim + barrier_insert)
  ↓ arc: always → wait_for_all_barriers
wait_for_all_barriers (polls barrier count, self-loops)
  ↓ arc: barrier_count>=5 → prepare_mds_work
```

After:

```
fetch_X (kind: loop with cursor, concurrency=100)
  ↓ loop.done
mark_X_done (CTE: data_check + barrier_insert, no reclaim needed)
  ↓ arc: always → wait_for_all_barriers
wait_for_all_barriers (unchanged)
  ↓ arc: barrier_count>=5 → prepare_mds_work
```

Four steps removed per data type × 5 data types = 20 steps removed from
the playbook.  The remaining reclaim concern (worker crash during
processing) is handled by the driver-provided reclaim prelude inside the
cursor's claim SQL itself.

## Implementation plan (multi-PR)

1. **Pydantic models**: add `CursorLoopSpec`, extend `LoopSpec` to accept
   a `cursor` instead of `in_`.  Reject playbooks mixing both.
2. **Driver registry**: `noetl.core.cursor_drivers` with
   `postgres.PostgresCursorDriver` as the first implementation.
3. **Engine dispatch**: `_issue_loop_commands` detects `loop.cursor`,
   dispatches `max_in_flight` worker commands with a new control arg
   `__cursor_worker: True`.
4. **Worker runtime**: new path in `nats_worker` that handles
   `__cursor_worker` commands — opens driver handle, runs the
   claim-process-release loop, emits one terminal `call.done` at
   exhaustion.
5. **Aggregation**: `loop.done` trigger condition changes for cursor
   loops: fires when `worker_call_done_count == dispatched_workers` per
   epoch.
6. **PFT migration**: rewrite `test_pft_flow.yaml` to use cursor loops;
   delete the `load_patients_for_X` / `claim_patients_for_X` /
   `wait_for_all_barriers` steps.
7. **Docs**: user-facing guide + this design note under
   `docs/features/noetl_cursor_loop_design.md`.

Backwards compatibility: `loop.in` continues to work unchanged.  Cursor
is opt-in per step via `loop.cursor`.

## Open questions

- **Per-item idempotency key**: should the engine compute a stable hash
  of the claimed row so that a crashed worker's partial writes can be
  deduped on resume?  Tentatively: the claim statement itself should
  return a `job_id` / `work_id` column that the item chain uses as an
  idempotency key.  Not an engine concern.
- **Dynamic concurrency**: allow `max_in_flight` to ramp up/down based
  on throughput?  Out of scope for the first version.
- **Cross-driver transactions**: a cursor over postgres with a save task
  that writes to mysql — is the claim-process-release atomic enough?
  The claim commits immediately, so the row is marked `claimed` even if
  the save fails.  Reclaim (via stale-claim timeout in the claim prelude)
  is the recovery mechanism.  Document this clearly.
