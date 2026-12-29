---
sidebar_position: 30
title: Optional Distributed Fan‑Out Mode (Non‑standard Profile)
description: An optional execution profile for distributing loop iterations across workers without contradicting DSL v2 semantics
---

:::caution[Python-era design proposal]
The sections from [Python-era distributed fan-out mode](#python-era-distributed-fan-out-mode) to the end of the
page are a design proposal for an optional "distributed fan-out" profile, written for the Python-era platform,
which noetl/noetl removed in `25bef859` (2026-08-30). The profile as specified here is not implemented on the Rust platform, and its activation
keys (`loop_mode: fanout`) do not exist there. [Distributed fan-out mode on the Rust
platform](#distributed-fan-out-mode-on-the-rust-platform) describes how loop iterations are dispatched and
distributed today.
:::

## Distributed fan-out mode on the Rust platform

Checked on 2026-12-24 against noetl/server v4.11.3 (`5379ba34`), noetl/worker `main` (`7d712ea`), noetl/tools v6.6.0 (`293bdd18`) and noetl/cli v9.27.0 (`beb1a9f`). File paths below are in
noetl/server unless another repository is named. For cursor loops, see
[Cursor-driven loops — implementation status](./noetl_cursor_loop_implementation.md).

The Rust platform has no separate fan-out profile. A sequential or parallel `loop:` on a step other than
`start` is expanded by the orchestrator (`orchestrate-core`, which runs on the server or as the
off-server `__orchestrate__` drive on the system worker pool) into one ordinary command per iteration; a loop on
`start` is expanded by the server's initial dispatch, and a cursor loop alternates claim commands with body
commands. The resulting commands are published to the execution's
worker pool, where the workers of that pool claim them as competing
consumers. So the iteration commands of `loop.spec.mode: parallel` can run at the same time on different workers
of the pool, although one worker may claim several of them. There is no `loop_mode`, no `executor.spec` fan-out policy,
and no shard, fan-in or reducer machinery of the kind the proposal below describes.

### Loop modes

| Field | Behaviour on the Rust platform |
|---|---|
| `loop.in` | Collection expression. Required for `sequential` and `parallel`; a cursor loop uses `loop.cursor` instead (`orchestrate-core/src/parse.rs`). |
| `loop.iterator` | Name under which each item is bound. Must not be empty. |
| `loop.spec.mode: sequential` (default) | If the collection is non-empty, dispatches iteration 0 on entry, then, while no step or loop iteration has failed, the next iteration each time the previous one completes (`orchestrate-core/src/orchestrator.rs`, `orchestrate-core/src/playbook.rs`). |
| `loop.spec.mode: parallel` | Dispatches every item at once on entry (`orchestrate-core/src/orchestrator.rs`). |
| `loop.spec.mode: cursor` | Claim-based loop: the orchestrator runs the `loop.cursor.claim` SQL as a tool command, fans the step body out over the claimed rows, and re-claims until a claim returns no rows. |
| `loop.spec.max_in_flight` | Parsed but not read. The parser warns that it does not bound fan-out, because a parallel loop dispatches every item at once, and points cursor loops to `loop.spec.frame.row_concurrency` (`orchestrate-core/src/parse.rs`). |
| `loop.spec.frame.row_concurrency` | Cursor loops only. Bounds how many body commands of one frame are in flight. Defaults to 1 and is floored at 1 (`orchestrate-core/src/orchestrator.rs`). `loop.spec.frame.max_rows` also defaults to 1, and the orchestrator only injects `__frame_max_rows` into the claim SQL for rendering; the claim is bounded by it only if the authored SQL enforces the bound, typically with `LIMIT {{ __frame_max_rows }}`. |
| `loop_mode`, `executor` | Not part of the server's playbook grammar. Neither is in the server's known-key lists (`orchestrate-core/src/parse.rs`), and no runtime reads `loop_mode`. The CLI's local runtime accepts a CLI-only top-level `executor:` block (`profile`, `requires`, `spec.entry_step`, `spec.final_step`; noetl/cli `src/dsl/mod.rs`), which has no `loop_mode`. The step-level fragment in section 3.2 below also has no `tool`, which every step needs (`orchestrate-core/src/playbook.rs`). |

When a sequential or parallel loop step other than `start` is entered, the orchestrator evaluates `loop.in`
(`orchestrate-core/src/evaluator.rs`). An array is used as is; an object becomes a list of
`{key, value}` items; a non-negative integer `n` becomes `[0, n)`, and a negative or floating-point number (including `3.0`)
becomes an empty collection; a string is parsed as a JSON array or otherwise split
on commas and newlines. A `null` or boolean result fails the execution with a validation error that names the
loop step. An empty collection emits `step.enter` and a synthetic `step.exit` with an empty result, so the
step's `next` arcs still run, and dispatches no command.

If the `start` step itself has a sequential or parallel `loop:`, the server's initial dispatch handles it
(`src/handlers/execute.rs`). It requires `loop.in` to resolve to a JSON array, with no object, number or
string coercion, and it follows the same parallel/sequential rule for the first dispatch: a sequential
loop on `start` gets only iteration 0 there for a non-empty array, and the orchestrator dispatches the later iterations. Since noetl/server v4.11.5, an empty array
emits `step.enter` with `iterations_expected: 0` together with a synthetic `step.exit`, and dispatches
no command. The server then drives the orchestrator from that `step.exit`: directly after recording the
execution as started, or, when events are published for later materialization, after the events are
materialized (`src/handlers/execute.rs`, `src/handlers/internal.rs`). The step completes with an empty result
list, and its `next` arcs are evaluated.

Since noetl/server v4.11.7, the initial dispatch also handles `mode: cursor` on `start`. It does not evaluate
`loop.in`; it writes `step.enter` with `__cursor_loop: true` (and no `iterations_expected`) together with the frame-0
claim command in one batch, and dispatches that claim. The orchestrator then runs the remaining frames as it
does for a cursor loop entered later in the workflow. A cursor loop without a `loop.cursor` block fails the
execute request with a validation error. The server plans and validates the initial dispatch before writing
`playbook_started`, so such a validation error, or a non-array `loop.in` on a sequential or parallel loop, leaves
no execution behind (`src/handlers/execute.rs`).

### Iteration commands and distribution

- **One command per iteration.** Each iteration is built by `build_iteration_command`
  (`orchestrate-core/src/commands.rs`). The item is bound under the iterator name and under
  `iter.<iterator>`; `_index` / `iter._index` is the zero-based index and `_total` / `iter._total` is the
  iteration count (for a cursor body, the row count of the frame). For a single-tool step other than `rhai`, the item, `_index` and `_total` are also
  added to the tool's `args`. A tool pipeline's `task_sequence` configuration is a list, so nothing is added to
  its tasks' `args`; pipeline tasks see the iteration values through the command's render context. A tool pipeline becomes one `task_sequence` command, so the
  whole pipeline of one iteration runs on the worker that claims that command.
- **Iteration identity.** The server stores each iteration command with the id
  `<execution_id>:<step>:<event_id>:i<index>` and records `iteration_index`, `iteration_total`,
  `iterator_step` and `item_var` in the `command.issued` metadata (`src/handlers/execute.rs`). The iteration command metadata has no
  `loop_id`, `shard_id` or `iter_key`.
- **Workers.** Iteration commands are ordinary commands. They are published to the execution's pool segment:
  an `execution_pool` override if one is set, otherwise `system` or `subscription` for playbook paths under
  `system/` or `subscription/`, otherwise `shared` (`src/handlers/execute.rs`). Workers of that pool claim
  commands from the EHDB command bus as competing consumers, so each command goes to exactly one worker
  (noetl/worker `src/command_bus.rs`). Parallel iterations can therefore run at the same time on different
  workers of the pool, but placement is up to which worker claims each command. Each worker runs at most `WORKER_MAX_CONCURRENT` commands at once (default 4,
  noetl/worker `src/config.rs`). The worker that claims an iteration command runs only that command; it does not
  expand the loop.
- **Sharding is per execution, not per iteration.** The server maps an `execution_id` to one of 4096
  xxHash64 partitions and then to `partition % NOETL_SHARD_COUNT` (`NOETL_SHARD_COUNT` defaults to 1), and
  execution-affinity forwarding between server replicas is opt-in: it is inert unless
  `NOETL_EXECUTION_AFFINITY=true`, `NOETL_SHARD_COUNT` is greater than 1, and `NOETL_PEER_URL_TEMPLATE` is set
  (`src/sharding.rs`, `src/state.rs`). Every iteration command of an execution
  belongs to that one execution, so all of them map to the same execution-affinity shard. Command-bus routing
  is separate: per-shard command subjects for the system pool, controlled by `command_shard_count` and the
  shard-subject route flag, are off by default (`src/handlers/execute.rs`). On the worker, `AffinityConfig`
  (noetl/worker `src/sharding.rs`) is runtime-inert: nothing outside tests reads it. The worker's
  `NOETL_SHARD_INDEX` / `NOETL_SHARD_COUNT` affect EHDB event-log shard ownership only when
  `NOETL_EHDB_EVENTLOG_BACKEND=durable_segment` is selected (default `local_reference`, noetl/worker
  `src/ehdb/eventlog_backend.rs`). Since noetl/worker v7.1.1, the worker refuses to start unless
  `NOETL_SHARD_COUNT` divides 4096 (1, 2, 4, and so on up to 4096) and `NOETL_SHARD_INDEX` is less than
  `NOETL_SHARD_COUNT`. This check applies in both command and subscription mode, whatever the EHDB backend
  (noetl/worker `src/sharding.rs`, `src/main.rs`).

### Completion, results and failure

- **Fan-in (sequential and parallel loops).** The orchestrator emits one `step.enter` whose context carries `iterations_expected` (for a loop on
  `start`, the server's execute handler emits it, with the value under `result.context`). For a non-empty loop without failures, the step
  completes only when that many distinct iteration `command_id`s have completed; completions are deduplicated
  by `command_id` (`orchestrate-core/src/state.rs`). The step result is then the list of per-iteration
  results in arrival order, which in parallel mode may differ from dispatch order. When the completed loop
  step's `next` arcs are evaluated, `event.name` is set to `loop.done` (`orchestrate-core/src/orchestrator.rs`).
  There is no `fanin.*` projection. A `mode: cursor` loop works differently: its `step.enter` carries
  `__cursor_loop: true`, claim and body completions do not complete the step, and the step completes only when a
  claim returns no rows, with the result `{"cursor": "drained", "frames": N}`.
- **Sequential re-evaluation.** Before dispatching the next sequential iteration, the orchestrator evaluates
  `loop.in` again against the current context and picks the item at the next index, while
  `iterations_expected` stays at the count from entry. If the collection no longer has an item at that index, no
  further iteration is dispatched in that pass, and the step does not complete unless a later completion event
  re-evaluates `loop.in` to a collection that has an item at that index.
- **Failure.** Since noetl/server v4.11.8, a `command.failed`, `action_failed` or `step_failed` event records a
  failed iteration of a loop step and keeps the first error. A loop command that parks waiting for a callback
  stays outstanding until it is settled by `call.done` or by a failure event; a failed `call.done` callback
  is also recorded as a failed iteration. The loop step itself becomes failed once every
  iteration already issued for it has completed or failed; a non-loop step is marked failed immediately
  (`orchestrate-core/src/state.rs`). On every drive pass, before dispatching anything, the orchestrator checks
  for failures. Once a step has failed or a loop has a failed iteration, it issues no new commands and waits
  for outstanding work: every expected iteration of a parallel loop, the commands already issued by a
  sequential or cursor loop (including the pending first command of a loop that was just entered), and other running steps. It does not cancel work already issued. When that work
  has drained, it ends the execution with `playbook.failed`. A late `command.claimed` or `command.started`
  event does not reopen a completed or failed step (`orchestrate-core/src/orchestrator.rs`,
  `orchestrate-core/src/state.rs`). There is no fail-fast, partial-success or allow-partial policy.
- **Retries.** Retries inside an iteration are the tool's own `retry:` settings or, in a tool pipeline,
  a `spec.policy.rules` rule whose matching `then.do` (or `else.then.do`
  for a catch-all rule) is `retry`; the other verbs (`jump`, `break`, `fail`, `continue`) control pipeline flow (noetl/tools
  `src/tools/task_sequence.rs`). `tool.eval` is deprecated and inert: it is validated, but no runtime
  evaluates it (`orchestrate-core/src/playbook.rs`). There is no server-side job-level retry of a failed
  iteration. If a worker dies while holding a claimed command, the server's orphan-command sweep ends the
  execution with `playbook.failed`, after a worker-heartbeat TTL and a grace period, when the execution's latest
  outstanding `command.claimed` belongs to a worker that is no longer live, instead of re-queueing the command (`src/handlers/orphan_sweep.rs`).
- **Events.** The runtime does not emit `loop.fanout.started`, `loop.shard.enqueued`,
  `loop.shard.started`, `loop.shard.done`/`failed` or `loop.fanin.completed`. The replay projection still
  recognises `loop.shard.done`, `loop.shard.failed` and `loop.fanin.completed` if such events exist in a log,
  grouped by the loop id it reads from `meta.loop_id`, `meta.loop_event_id` or `meta.__loop_epoch_id`
  (`src/services/replay.rs`).

### Proposal items compared with the Rust platform

| Python-era proposal below | Rust platform |
|---|---|
| Activation through `executor.spec.loop_mode: fanout` or `step.spec.loop_mode: fanout` | No `loop_mode`. Parallel distribution is `loop.spec.mode: parallel`. |
| Server splits the iteration space into shards, each an independent step run | One command per iteration (parallel) or one at a time (sequential), all under the same step |
| `loop_id`, `shard_id`, `iter_key` identifiers | `<execution_id>:<step>:<event_id>:i<index>` command ids and `iteration_index` metadata |
| Fan-in tracker with complete / failed / partial states and `fanin.*` for `next[].when` | For sequential and parallel loops, completion by counting distinct iteration `command_id`s; `event.name == "loop.done"` on the loop step's arcs |
| Tool-level `eval` flow control and worker-local retry | `tool.eval` is inert; use tool `retry:` or pipeline `spec.policy.rules` |
| Job-level retry of shard runs | None; a dead worker's claimed command leads to `playbook.failed` through the orphan sweep |
| Reducer API (`set_shared`) | Not present. Aggregate in a later step that reads the sequential or parallel loop step's result list or external storage. |
| `fanout.fail_fast`, `fanout.allow_partial`, `fanout.max_job_retries` | Not present |

## Python-era distributed fan-out mode

Every section from here to the end of the page is the original design proposal, written for the Python-era
platform, which was removed in noetl/noetl `25bef859` (2026-08-30).

# Optional Distributed Fan‑Out Mode (Non‑Standard Profile)

This document defines an **optional** “distributed fan‑out” execution profile for NoETL DSL v2. It is designed to **coexist** with the **DSL v2** model (single-worker step run executing `step.tool` pipelines with tool-level `eval`) without contradicting it.

## Status and intent

:::note[Proposal, not implemented]
Server v3.165.5 has no `loop_mode` and no `executor.spec`. Nothing in `server`
or `orchestrate-core` reads `loop_mode`, and a step must have a `tool`, so the YAML
fragments on this page are design sketches that the server refuses. Today a loop's
iterations run as `loop.spec.mode: sequential | parallel | cursor`; see the
[DSL overview](/docs/reference/dsl/).
:::

- **standard default:** worker-local step pipelines; loops executed within the worker with `iter.*` isolation; routing via step `next[]` evaluated on the server.
- **This profile:** enables the server to **split loop iterations** into independent step runs (“shards”) and distribute them across worker pools when scale/out or tail-latency dominates.

> This mode is **not** a change to the core DSL concepts. It is a *profile* selected via `executor.spec` / `step.spec` policies. Playbooks remain valid DSL v2; only execution strategy changes.

---

## 1) When to use distributed fan‑out

Use this profile when:
- the loop collection is extremely large (10⁵–10⁹ items)
- per-iteration work is heavy and parallelizable across workers
- you need better cluster utilization than a single worker can provide for one step run
- you want per-iteration isolation as independent jobs for observability and retries

Avoid this profile when:
- strict in-order iteration is required
- per-iteration tasks depend on shared mutable state without reducers
- you need strict “single worker controls entire step pipeline” semantics for correctness

---

## 2) Compatibility with DSL v2

### What remains the same (MUST)
- Step structure remains: `when + tool(pipeline) + next[]`
- Tool-level flow control remains: `eval: expr → do: continue|retry|jump|break|fail`
- Results are reference-first; “sink” remains a pattern (storage task returning a reference)
- Server remains authoritative for:
  - validating playbooks
  - routing between steps (`next[]` evaluation)
  - persisting event log
- Workers remain authoritative for:
  - executing tool tasks
  - emitting task/step events

### What changes (ONLY in this profile)
- **Where loop iteration is executed:** the loop is not executed as a single worker-local iteration program; instead, the loop is **expanded** into many independent step runs.
- **Iteration identity and fan-in:** the runtime tracks shard/iteration ids and optionally merges/aggregates outputs via reducers or external storage.

> standard playbooks remain valid; fan‑out affects runtime scheduling, not playbook syntax.

---

## 3) Profile activation

Distributed fan‑out is activated by a policy flag. Recommended locations:

### 3.1 Executor-level policy (applies to all steps unless overridden)
```yaml
executor:
  kind: distributed
  spec:
    loop_mode: fanout     # standard default is "local"
```

### 3.2 Step-level override (preferred granularity)
```yaml
- step: process_items
  spec:
    loop_mode: fanout     # overrides executor default for this step
```

If neither is set, the runtime uses standard loop execution (worker-local).

---

## 4) Execution semantics

### 4.1 Token model and shard creation
In fan‑out mode, a step with a `loop` is treated as a **fan‑out transition**:

1. Server evaluates `step.when` and accepts a token for the step.
2. Server evaluates `loop.in` to a collection **descriptor** (not necessarily materialized).
3. Server splits the iteration space into **shards** and enqueues child tokens:
   - each child token is a **step run** with `args` containing iteration identity and the specific element (or a reference to it).

### 4.2 Shard identity (recommended)
Each iteration/shard MUST have stable identifiers:

- `loop_id` — stable id for the loop expansion instance
- `shard_id` — stable id for the shard
- `iter_index` — numeric index (if available)
- `iter_key` — key/cursor for idempotency (if available)

These identifiers should be present in:
- event envelope metadata
- result references emitted by storage tasks
- projection tables for monitoring

### 4.3 Worker execution of a shard
A shard is executed as a normal step run:
- worker runs `step.tool` pipeline
- tool-level `eval` applies normally
- `iter.*` exists but is **shard-local** (it represents the current iteration only)

> In fan‑out mode, `iter.*` is still available, but it no longer represents a loop cursor across pages/items; it represents **one** loop element.

### 4.4 Retry semantics in fan‑out mode
Retry remains **worker-local** via `eval` on the failing task.

Additionally, the server MAY offer **job-level retry** for shard step-runs:
- if a worker fails mid-run (crash, lease expiry)
- if the shard run reaches a terminal `step.failed` and policy allows re-enqueue

Job-level retry MUST be bounded and must preserve idempotency keys (`iter_key`, `shard_id`).

---

## 5) Fan‑in / completion semantics

Fan‑out introduces a fan‑in boundary: the original step is not “complete” until all shards are terminal.

### 5.1 Fan‑in tracking (server responsibility)
The server MUST maintain a fan‑in tracker keyed by `loop_id` that records:
- total expected shards (or completion condition)
- shard states (pending/running/succeeded/failed)
- retries used
- references to shard outputs

### 5.2 Completion condition
The step fan‑out instance transitions to one of:
- **complete** — all shards succeeded (or policy allows partial success)
- **failed** — one or more shards failed and policy requires all succeed
- **partial** — some shards failed but policy allows proceed

### 5.3 Routing after fan‑in
Only after fan‑in reaches a terminal state does the server evaluate the parent step’s `next[]` transitions.

Recommended: the server exposes a synthesized `vars`-like projection for `next[].when`, e.g.:
- `fanin.status`
- `fanin.succeeded`
- `fanin.failed`
- `fanin.refs` (result references list or a pointer)

> The playbook itself does not define this structure; it is runtime-provided state for `next[]` guards.

---

## 6) Shared state and reducers

### 6.1 Why reducers are needed
In fan‑out mode, shard runs are independent and may execute in parallel on many workers. Shared mutable writes (to `ctx` or `vars`) are unsafe unless coordinated.

### 6.2 Rule: avoid shared writes by default
- Shards SHOULD NOT write shared `ctx` directly.
- Shards SHOULD write outputs to external storage and return references.

### 6.3 Reducer pattern (optional)
If you need aggregation, define a separate **reduce step** that consumes shard outputs.

Two recommended reducer approaches:
1) **External store aggregation** (preferred):
   - each shard writes rows/objects tagged with `loop_id` and `shard_id`
   - reduce step queries/aggregates using SQL/object listings
2) **Runtime reducer API** (advanced):
   - explicit atomic ops like `set_shared` with commutative reducers (sum, min, max, append, merge)
   - only safe for associative/commutative operations and must be explicitly enabled

---

## 7) Pagination interaction

Pagination remains standard and **worker-local** inside a shard when the shard’s job is “fetch pages for one endpoint”.

However, fan‑out is typically used for:
- splitting **endpoints** or **items** across shards
- not splitting pages of a single endpoint across workers (unless the API supports independent page ranges)

Recommended patterns:
- fan‑out across endpoints; within each shard, paginate pages sequentially via `eval: jump` and `iter.page`
- fan‑out across independent page ranges only if the API allows `page=N` random access and merging is externalized

---

## 8) Event model additions (profile-specific)

The event taxonomy remains compatible, with added fields for fan‑out:

- `loop.fanout.started` (server): loop expanded, `loop_id`, shard count
- `loop.shard.enqueued` (server): child step run created
- `loop.shard.started` (worker): shard step run started
- `loop.shard.done/failed` (worker): shard terminal
- `loop.fanin.completed` (server): fan‑in terminal state reached

All shard task events (`task.started/task.processed`) remain unchanged; they include shard metadata.

---

## 9) Operational considerations

### 9.1 Backpressure and limits
Fan‑out mode must enforce:
- max shards per loop
- max concurrent shards (cluster backpressure)
- shard queue TTL and lease timeouts

### 9.2 Idempotency
Because shards can be retried at job level, shard storage writes SHOULD be idempotent:
- include `(execution_id, loop_id, shard_id, iter_key)` in primary keys or dedupe keys
- use upsert semantics for “exactly-once” effect when needed

### 9.3 Failure policies
Define policies at `executor.spec` or `step.spec`:
- `fanout.fail_fast`: stop early on first shard failure
- `fanout.allow_partial`: allow proceed with partial success
- `fanout.max_job_retries`: job-level retries if worker dies or step fails

---

## 10) Summary

Distributed fan‑out is an **optional execution profile** that:
- keeps the standard DSL intact
- changes *runtime scheduling* for loop steps to distribute iterations across workers
- requires careful fan‑in tracking and, when needed, reducer/aggregation steps
- is best for large-scale independent iteration workloads, including quantum parameter sweeps

DSL v2 remains the default and simplest model; fan‑out is a scalability mode selected by policy.

