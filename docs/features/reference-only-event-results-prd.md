---
title: "PRD: Reference-Only Event Results and Worker-Owned Data Plane"
description: "Refactor NoETL runtime so event.result stores status and references only, while workers persist full payloads directly to result storage."
sidebar_position: 60
---

:::caution[Python-era PRD]
The sections from [Python-era reference-only event results PRD](#python-era-reference-only-event-results-prd) to the end of the
page are a product requirements document written for the Python-era platform, which noetl/noetl removed in
`25bef859` (2026-08-30). Several of its requirements, such as keeping all output data out of
`event.result` regardless of size, the server rejecting events that carry output data, `result_schema_version: 2`,
the `relational|nats|object_store` reference types, and the `REFERENCE_NOT_AVAILABLE` error, are not how the Rust
platform stores or resolves step results. [Reference-only event results on the Rust
platform](#reference-only-event-results-on-the-rust-platform) describes the current behavior.
:::

## Reference-only event results on the Rust platform

Checked on 2026-12-30 against noetl/server v4.11.9 (`11d88019`; `main` `cf75f3eb` changes only comments),
noetl/worker v7.1.1 (`a46e2fe8`; `main` `8e838b37` changes only comments), and noetl/tools v6.6.0 (`293bdd18`,
pinned by worker v7.1.1) and v6.7.0 (`8e1fbe8b`). File paths below are in noetl/server unless another
repository is named. For the wider split between control-plane events and result storage, see
[NoETL Data Plane Architecture](./noetl_data_plane_architecture.md).

PostgreSQL `noetl.event` is the authoritative event store. The Rust platform records step results in events,
but it does not make `event.result` strictly reference-only: the worker emits a tool result inline when it is
within the inline budget, and tries to replace a larger result with a reference. The inline budget is a rule
about what the worker emits. The server does not write the `__orchestrate__` drive's command events to
`noetl.event`; the drive command is recorded only in `noetl.command` (`src/handlers/execute.rs`,
`src/handlers/events.rs`). The optional
permanent-log leaning described below can move smaller inline results out of stored rows.

### Event result shape

- The database constraint `chk_event_result_shape` requires `noetl.event.result` to be null or an object with a
  string `status`, and allows only the top-level keys `status`, `reference`, and `context`; `reference` and
  `context` must be objects when present (`db/ddl/postgres/schema_ddl.sql`). It does not limit the size of `context` and does
  not require a reference.
- On ingest, the server builds that envelope in `build_result_object` (`src/handlers/events.rs`). A worker
  `call.done` sends `{command_id, call_index, result: <result object>}` as its event context (noetl/worker
  `src/executor/command.rs`), and the server stores the event context as `result.context`. The stored row is
  therefore normally `{status, context: {command_id, call_index, result: ...}}`, with the tool result inside
  `result.context.result`.
- The server scrubs credential-like values from the envelope (`sanitize_sensitive_data`, `src/sanitize.rs`), but
  it does not reject an event because its context contains tool output. There is no `result_schema_version`
  field and no ingest check that rejects output data.

### Inline results and references

The worker builds the `call.done` result object in `build_call_done_result` (noetl/worker
`src/executor/command.rs`), after scrubbing credentials from a copy of the tool result (noetl/worker
`src/scrub.rs`).

- **Inline.** If the serialized tool result is at most `NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES` (default `102400`,
  100 KiB), the worker emits `{status, context}` with the tool result inline. The `__orchestrate__` drive result
  is always emitted inline, whatever its size, because the server decodes it to advance the drive.
- **Over budget.** For a larger result, the worker calls `PUT /api/result/{execution_id}` and stages the result
  in a same-node shared-memory cache. The shape it emits depends on whether the PUT returned success and
  whether the shared-memory stage succeeded:
  1. Durable store and shared memory: `{status, context: {data: {_ref, _uri}}, reference}`. `reference.kind` is
     `result_ref`, and `reference` also carries the legacy `ref`, `store`, `scope`, `meta` (`bytes`, `sha256`,
     content type), the shared-memory `ipc` hint, and `extracted`, a summary built with a budget of
     `MAX_EXTRACTED_BYTES` (4096 bytes). The worker then stamps `reference.uri` with the canonical logical URI
     `noetl://<tenant>/<project>/results/<eid>/<step>/<frame>/<row>/<attempt>` (`stamp_logical_uri`; tenant and
     project default to `default`, noetl/tools `noetl-locator`). `_uri` is always that canonical URI. `_ref` is the
     canonical URI when `NOETL_RESULT_MINT_AUTHORITATIVE` is enabled on the worker, and the legacy
     `noetl://execution/<eid>/result/<name>/<id>` reference otherwise.
  2. Durable store only: the same reference without the `ipc` hint.
  3. Shared memory only: `{status, reference}` carrying the shared-memory hint. That hint has no `ref`, and
     the worker's reference resolver looks references up by `ref`, so downstream steps cannot recover the
     result from it.
  4. Neither: `{status}` only.
- The PUT happens while the result object is built, before the `call.done` event is emitted. When the PUT
  fails, the worker emits no `result_ref`; it emits a shared-memory reference or a status-only result instead.
  A successful PUT does not by itself prove that the bytes were stored: with
  `NOETL_RESULT_STORE_DUAL_WRITE=false`, the server skips the `noetl.result_store` insert but still returns a
  minted reference (`src/handlers/result_store.rs`, `src/services/result_store.rs`), and the worker's optional
  emit-time staging to the result tier (`NOETL_RESULT_PRODUCER_STAGE`, default off) is best-effort
  (noetl/worker `src/result_producer_stage.rs`).
- The PRD's reference `type` values (`relational`, `nats`, `object_store`) are not the reference shape the
  worker emits. The durable store is server-mediated: `PUT /api/result/{execution_id}` writes
  `noetl.result_store` while `NOETL_RESULT_STORE_DUAL_WRITE` is `true` (the default), and
  `GET /api/result/resolve?ref=...` reads a result back (`src/handlers/result_store.rs`). If the legacy
  `noetl.result_store` row is missing, that lookup falls back to the JSON result tier and searches by
  execution and step; when a step has tiered more than one object, for example across frames or retries, it
  returns one of them (`src/services/result_store.rs`). The PUT response
  returns `expires_at` as null (`src/services/result_store.rs`).

### Permanent log leaning

With `NOETL_PERMANENT_LOG_LEAN` enabled (default off), the server's event materializer can move an inline step
result larger than `NOETL_PERMANENT_LOG_INLINE_MAX_BYTES` (default `512` bytes) out of the persisted
`noetl.event` row into the result store (`src/services/permanent_log_lean.rs`, `src/config/app.rs`). The
transform runs only on the materializer path (`src/handlers/internal.rs`), which writes worker events only
when publish-only ingest is active: `NOETL_EVENT_INGEST_PUBLISH_ONLY` is on (default off), an event transport
is configured, and the execution is not a `system/` execution (`src/handlers/event_write.rs`). With the
default synchronous insert, the lean flag does not change the stored row. If staging the payload fails, it
stays inline. The rewritten result carries `kind: result_ref` and an `extracted` summary, but it drops the
inline `context` and does not add the `reference.uri` or `context.data` accessors that the worker puts on an
over-budget result. The same flag also moves `command.issued` inputs above the same floor out of the event's
`context` column and leaves a `__context_ref__` marker in their place.

### Reading results

- **Worker.** Before rendering a command, the worker uses a heuristic to decide whether to resolve an upstream
  step's reference: it scans the serialized command input for the step name and resolves the reference when a
  detected access needs the bulk of the result, or when the step has no summary to read from. Otherwise it
  leaves the `extracted` summary in place (`resolve_context_references` and `step_needs_bulk_resolution`,
  noetl/worker `src/executor/command.rs`). When the server builds execution state itself, its
  `NOETL_REFS_IN_STATE` setting (default `true`) keeps a reference that carries an `extracted` summary in
  that state, while a reference without `extracted` is still resolved inline; with it `false`, the server
  tries to resolve references inline before planning and leaves a reference as it is if the lookup fails
  (`src/config/app.rs`, `src/handlers/events.rs`). By
  default the worker reads `GET /api/result/resolve?ref=...`. When `NOETL_RESULT_URI_RESOLVE` or
  `NOETL_RESULT_MINT_AUTHORITATIVE` is enabled and the reference carries a canonical URI, the worker first
  tries the result tier by that URI and falls back to `GET /api/result/resolve`. A reference that is not found or fails to resolve is logged as a warning and left
  as the summary. The worker does not raise a `REFERENCE_NOT_AVAILABLE` error, and that code does not appear in
  the server, worker, or tools sources checked here.
- **Explicit fetch.** A playbook can fetch a stored result with a `kind: artifact` step using `action: get`
  and `input.result_ref`. The artifact tool delegates that fetch to the `result_fetch` implementation
  (noetl/tools `src/tools/artifact.rs`, `src/tools/result_fetch.rs`). `result_fetch` itself is not a playbook
  tool kind: the server rejects it when a playbook is registered (noetl/server
  `src/services/catalog.rs`, `orchestrate-core/src/playbook.rs`).
- **Status APIs.** `GET /api/executions/{execution_id}/status` returns the execution status, current step, and
  progress counts, and a cancelled flag, without event results (`src/services/execution.rs`).
  `GET /api/executions/{execution_id}` returns up to the 2000 most recent events and resolves stored result
  references into the response, so that response can include full result payloads (`hydrate_status_result`,
  `src/services/execution.rs`). An unresolvable reference is left as stored.

### Tool pipelines

A step whose `tool` is a list runs as a `task_sequence` in noetl/tools
(`src/tools/task_sequence.rs`). On success, each item's data is recorded in the aggregated result under its
task label, and running the same label again replaces that label's entry. Each completed item's result is also
placed in the running context under its label, so later items can read it as `{{ label.field }}` (or
`{{ label.data.field }}` when the result is an object without a `data` key), as well as through `set:` and
`input:` bindings. The tool does not keep a `_prev` pointer. A
`do: jump` can target a task label or `previous` (also `prev`, `_previous`, or `@previous`), which jumps one
task back; `previous` from the first task is not a valid target.

## Python-era reference-only event results PRD

Every section from here to the end of the page is the original PRD written for the Python-era platform, which
was removed in noetl/noetl `25bef859` (2026-08-30).

# PRD: Reference-Only Event Results and Worker-Owned Data Plane

## 1. Context

Tracking issue: `AHM-4124`  
Trigger: Final Jira comment (`focusedCommentId=48137`) and production runtime pressure caused by oversized event payloads.

Current pain:
- Large tool outputs are still flowing through worker -> server API -> `event.result`.
- This bloats the event table, increases serialization/deserialization overhead, and drives memory pressure in server/worker paths.
- Status queries should evaluate execution state, not transport full payload bodies.

## 2. Problem Statement

NoETL control-plane events are mixing two concerns:
- **Control-plane state** (success/failure/routing metadata).
- **Data-plane payloads** (large result bodies).

This coupling causes:
- DB bloat in `event.result`.
- Slow execution/status reads.
- Increased OOM risk under heavy playbooks.
- Tight coupling between worker progress and server payload handling.

## 3. Product Goal

Make NoETL runtime strictly **reference-only** for the worker/server contract:
- `event.result` stores control-plane information only:
  - status / error envelope
  - context fields required for conditional logic
  - reference pointers to full payload
- Full payload is persisted directly by worker to result storage.
- Server API handles state transitions and references, not bulk data transport.

## 4. Non-Goals

- No redesign of playbook DSL semantics.
- No change to credential/keychain storage model.
- No change to user-facing success/failure semantics.

## 5. Success Criteria

Functional:
- No new large payload blobs are written into `event.result`.
- Conditional expressions continue working using context fields and references.
- Worker can retrieve prior step outputs by resolving references (not via embedded payload).

Performance/SRE:
- Reduce average `event.result` byte size by >= 90% for heavy executions.
- Reduce status API payload and query cost for high-volume executions.
- Eliminate payload-induced server OOM scenarios attributable to event-result body inflation.

## 6. User Stories

1. As an operator, I can query execution status quickly without loading large tool bodies.
2. As a playbook author, I can use `when` expressions with context fields exactly as today.
3. As a runtime worker, I can persist/reload full result data via references across retries, loops, and pagination.
4. As a security reviewer, I can confirm references contain no raw credentials or secrets.

## 7. Requirements

### 7.1 Control-plane event contract

`event.result` is an object that carries `reference` and `context` attributes for runtime control-plane behavior.

`event.result` must contain:
- `status`: `ok|error|skipped|break|retry|...`
- `error`: normalized error envelope (if present)
- `reference` (optional): reference object or array of references (manifest), present only when data is persisted by a storage tool
- `context` (optional): size-limited scalar/object fields used by routing and templates
- `meta`: bytes/hash/content-type/store/scope

`event.result` must **not** contain output data at all, regardless of size. It is reference-only.

### 7.2 Worker-owned persistence

Worker must:
- Pass tool output between tool items inside the same step pipeline.
- If a downstream storage tool is defined (for example Postgres), persist output there and build `reference` from that storage location.
- If no storage tool is defined, omit output data entirely and emit execution status only.
- Build/update `context` from actual result data on worker side before event emission.
- Emit only control-plane metadata in completion events: status + optional `reference` + optional `context`.
- Persist-before-emit: worker must not emit `reference` until storage write succeeds.
- Resolve references explicitly when downstream task needs full body.
- Keep task-result pointers **latest-only** inside `tool: []` execution scope:
  - key is task label; if omitted, key is positional task index key (`task_<index>`)
  - value is the latest envelope (`status` + optional `reference` + optional `context`) for that key
  - repeated execution via `goto`/`jump`/retry overwrites the same key
  - `_prev` always points to the latest executed task envelope
  - pointer scope is local to that step pipeline only; cross-step sharing requires explicit context assignment.
- Recovery contract for restart-before-persist / missing reference:
  - if data is not persisted yet, runtime treats output as uncommitted
  - downstream access failure must surface `error.code=REFERENCE_NOT_AVAILABLE`
  - policy may replay by `jump` back to producer task (including `to: previous` in task sequence scope) to regenerate and persist again.

### 7.3 Server responsibilities

Server must:
- Accept and persist only reference-only events; reject event payloads that include output data.
- Use context fields for state transitions and `when` evaluation context.
- Return only state + optional reference/context in execution/status APIs; never hydrate output payload bodies on status paths.

### 7.4 Reference guarantees

Every stored reference must include:
- `type` (required): `relational|nats|object_store`
- `auth_reference` (optional): reference to auth/keychain record ID used to access the data location
- relational reference fields when `type=relational`: `db_url`, `schema`, `table`, `record_id` (or equivalent key fields)
- NATS reference fields when `type=nats`: subject/bucket + key/stream locator, and payload size must be `< 1MB`
- object store reference fields when `type=object_store`: direct object URL
- integrity metadata (`bytes`, `sha256`, `content_type`, `compression`)
- ttl/scope policy: for `nats` and `object_store`, TTL should be explicitly configurable; if omitted, use storage default/unlimited behavior. No TTL policy is required for relational references.

### 7.5 Security and compliance

- No credentials/tokens in context fields.
- `auth_reference` may point to credential/keychain records by ID only (never inline secrets).
- Preserve existing auth controls for resolved data access.

## 8. Target Architecture

### 8.1 Data-plane vs control-plane split

- Control-plane: server, execution state machine, event ingestion, routing metadata.
- Data-plane: worker result storage and retrieval via reference resolver.

### 8.2 Write path (target)

1. Task runs in worker.
2. If the step pipeline includes a storage tool (for example Postgres), worker stores output there and constructs `reference` (db/schema/table/record details).
3. If no storage tool exists in the pipeline, worker omits output payload and keeps only execution status (and optional context).
4. Worker updates in-step latest pointer map by task label/index; any repeated task execution replaces prior pointer for that key.
5. Worker emits event with status + optional `reference` + optional `context`.
6. Server persists compact event and updates projections.
7. If worker crashes before step 5, no committed reference is assumed; replay policy jumps back to producer and re-fetches/re-stores data.

### 8.3 Read path (target)

- Status APIs return compact state + reference/context values.
- Full payload retrieval requires explicit resolve call/tool using `reference`.

## 9. Schema and API Changes

### 9.1 Event payload schema (versioned)

Introduce `result_schema_version: 2` with strict shape validation.

Cutover policy:
- Worker/server communication is v2-only after rollout gate.
- No dual-read compatibility mode for legacy large-payload event contracts.
- Existing legacy heavy rows are removed from the event table during migration.

### 9.2 Reference indexing policy

- No dedicated reference projection table is required.
- Event table is the source for reference lookup and resolver/index operations.
- Add/confirm event-table indexes on execution id + step/task keys + event timestamp/type as needed.

### 9.3 API behavior

- `status`/execution endpoints must not hydrate full data bodies.
- Add/standardize resolver endpoint/tool contract for `reference` retrieval.

## 10. Migration Strategy

Phase 0: Prep
- Add telemetry for `event.result` byte size distributions and payload-in-event violations.

Phase 1: Hard cutover to reference-only v2
- Deploy worker and server together with v2-only contract.
- Server status endpoints ignore/avoid full payload fields.
- Expressions consume context/reference-aware state only.

Phase 2: Legacy data purge
- Delete legacy heavy rows from `event` table that contain inline payload bodies not needed for control-plane state.
- Keep only compact event rows required for current execution/state tracking and audit policy.

Phase 3: Enforcement
- Hard-reject oversized/noncompliant inline payload events at ingest.
- Enable alerting on any contract violations.

## 11. Acceptance Criteria

- Heavy playbook run completes with no large payloads in `event.result`.
- Loop/pagination/retry flows remain correct when only references are propagated.
- Execution status latency and memory profile improve versus baseline.
- No credential leaks detected in event rows or references.

## 12. Test Plan

Unit:
- Reference envelope schema validation.
- Context-field construction and size limits.

Integration:
- End-to-end heavy playbook with large pages.
- Retry + pagination + loop with reference-only propagation.
- Resolver correctness and auth checks.
- Crash/restart between tool completion and persist/emit path: verify missing-reference failure is classified as `REFERENCE_NOT_AVAILABLE` and replay via `jump to previous` succeeds.

Load/soak:
- Concurrent executions with large payload generation.
- Measure DB growth, API latency, memory usage, and OOM behavior.

## 13. Risks and Mitigations

- Risk: Broken expressions if context fields are incomplete.
  - Mitigation: context contract tests + migration guardrails.
- Risk: Reference resolution latency.
  - Mitigation: store selection tuning, caching, manifest strategy.
- Risk: Rollout mismatch between worker and server versions.
  - Mitigation: coordinated cutover gate and version precheck before enabling traffic.

## 14. Rollout and Observability

Metrics:
- `event_result_bytes` (p50/p95/p99)
- count of inline payload events over threshold
- resolver latency/error rate
- status API latency + memory
- worker/server OOM and restart rates

Dashboards/alerts:
- SLO alert on payload-in-event violations.
- SLO alert on status latency regression.

## 15. Dependencies

- Runtime event model and result storage standards:
  - `docs/reference/dsl/runtime_results.md`
  - `docs/reference/result_storage.md`
  - `docs/reference/tempref_storage.md`

## 16. Decisions (Resolved)

1. Step-pipeline storage behavior:
- In a `tool` list, output from earlier tool items is passed to later tool items.
- If a storage tool exists (for example Postgres as second item after HTTP), output is stored there and storage location details are sent as `reference` in `event.result`.
- If no storage tool exists, output data is omitted and only execution status is written to `event.result`.

2. Reference lookup model:
- No dedicated reference projection table; event table is sufficient.

3. TTL policy:
- No TTL policy required for relational references.
- For NATS/object-store references, TTL should be parameterized; if not set, use storage-system default/unlimited behavior.

4. Ingest enforcement:
- Server hard-rejects noncompliant inline payload events (no auto-externalize fallback in server ingest path).

5. In-step pointer behavior:
- `tool: []` result addressing is latest-only per task key (label or `task_<index>`).
- No historical pointer chain is kept in step context; history is represented by emitted events.

6. Replay behavior on uncommitted data:
- If worker restarts before persistence/event emission, data is treated as uncommitted.
- Consumer-side missing-reference errors use `REFERENCE_NOT_AVAILABLE` and are replayable via task-sequence `jump` (including `to: previous`).
## 17. Implementation Sequencing (Post-PRD)

1. Define and freeze v2 result envelope contract.
2. Implement worker data-plane writer + reference emitter.
3. Implement server compact ingest + status path hardening.
4. Implement resolver contract.
5. Execute legacy event-row purge plan and retention guardrails.
6. Run heavy-playbook validation and ship progressively.
