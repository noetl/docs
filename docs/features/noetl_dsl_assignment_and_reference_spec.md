# NoETL DSL Assignment and Reference Specification

:::caution[Python-era specification]
The sections from [Python-era DSL assignment and reference specification](#python-era-dsl-assignment-and-reference-specification)
to the end of the page are a development reference written for the Python-era platform, which noetl/noetl
removed in `25bef859` (2026-08-30). Several of its rules are not how the Rust platform handles assignment
and references: `output.ref` as the reference accessor, the `type`/`locator`/`auth_reference`/`meta`
reference object, the `_ref` naming and validation rules, a `resolve` tool kind, step-level `input`
bindings, `output` in arc-level `set`, and separate `ctx`, `step`, and `iter` scopes.
[DSL assignment and references on the Rust platform](#dsl-assignment-and-references-on-the-rust-platform)
describes the current behavior.
:::

## DSL assignment and references on the Rust platform

Checked on 2027-01-01 against noetl/server v4.11.10 (`209d6b1d`; `main` is the same commit), noetl/worker
v7.1.1 (`a46e2fe8`; `main` `b796db9` changes only comments), and noetl/tools v6.6.0 (`293bdd18`, pinned by
worker v7.1.1) and v6.7.0 (`8e1fbe8b`; `main` `b808ba8` changes `result_fetch` comments and docs, plus
tests). File paths below are in noetl/server unless another repository is named. The behavior described here
is that of distributed execution on the server and worker. For how results are stored and read back, see
[Reference-only event results on the Rust
platform](./reference-only-event-results-prd.md#reference-only-event-results-on-the-rust-platform).

PostgreSQL `noetl.event` is the authoritative event store. The Rust platform still uses `set` at the step
level and on `next` arcs, and a tool pipeline applies `set` between its items, but the scopes, the
reference accessor, and the way a stored result is loaded differ from the specification below.

In this section, "the orchestrator" means `orchestrate-core`, which evaluates step-level and arc-level
`set`, `when`, and loop `in:`. By default it runs as a wasm plug-in on a system-pool worker
(`NOETL_ORCHESTRATE_PLUGIN_DRIVE`, default `true`); the in-process server drive is the fallback
(`src/config/app.rs`).

### Where `set` is read

- **Step level.** `set` is a step key (`orchestrate-core/src/parse.rs`, `STEP_KEYS`). The step field is
  read as a map of assignment keys to values (`orchestrate-core/src/playbook.rs`).
- **Arc level.** On a router arc (`next.arcs[]`), `set` is an arc key next to `step` and `when`
  (`ARC_KEYS`). An `args` key on a router arc is ignored. In the older list form (`next: [{step: ...}]`),
  an entry's `args` is passed through without rendering or scope stripping, and a `set` on such an entry
  is ignored (`orchestrate-core/src/evaluator.rs`, `orchestrate-core/src/parse.rs`).
- **Under `spec`.** A step's `spec` defines only `next_mode`, `timeout`, and `on_error`
  (`STEP_SPEC_KEYS`), and the parser warns that no runtime reads `timeout` or `on_error`. `spec.set`
  is reported as an unknown key and ignored; unknown keys are warnings, not errors.
- **Inside a tool pipeline.** A step whose `tool` is a list runs as a `task_sequence` in noetl/tools. An
  item can carry its own `set`, and a rule under the item's `spec.policy.rules` can carry `then.set`
  (noetl/tools `src/tools/task_sequence.rs`). A single tool's `eval` rules are parsed, but no runtime
  evaluates them, so their `set_vars` have no effect (`orchestrate-core/src/playbook.rs`).

### Scopes

The orchestrator does not keep separate `ctx`, `step`, and `iter` stores for `set`. When it applies a
step-level or arc-level `set`, or the policy `set` values a pipeline returns, it strips a leading
`ctx.`, `iter.`, or `step.` and writes the bare key into one flat execution context. A bare key, or a
dotted key with any other prefix, is written as-is (`apply_set_mutations`, `orchestrate-core/src/state.rs`).
So `ctx.page`, `iter.page`, and `step.page` all write the same variable, `page`.

Templates can read that flat context through the `ctx` alias, which the orchestrator adds when it renders
unless the context already has a `ctx` key (`with_ctx_shims`, `orchestrate-core/src/orchestrator.rs`).
The `workload` key normally holds the original workload input, which `build_context` stores there
(`orchestrate-core/src/state.rs`). A `set` of `ctx.page` changes the top-level `page` but not
`workload.page`, so the two can differ. A `set` whose bare key is `workload`, such as
`ctx.workload`, replaces that key in the flat context.

Inside a tool pipeline, the worker-side `task_sequence` behaves differently: it writes a dotted key as a
nested object, so an item's `set: {iter.page: ...}` creates `iter.page` for later items in the same
pipeline (`set_nested_var`, noetl/tools `src/tools/task_sequence.rs`).

The `iter` namespace that loop iterations see is built per iteration command from the iterator variable,
`_index`, and `_total` (`build_iteration_command`, `orchestrate-core/src/commands.rs`).

### When `set` runs

1. When a step completes, its step-level `set` is rendered against the completion context, with the step's
   result exposed as `output`, and applied before `next` arcs are evaluated. Each completion's rendered
   values are persisted as a `ctx.updated` event, once per completion, and later passes fold those events
   latest-wins (`orchestrate-core/src/orchestrator.rs`, `orchestrate-core/src/state.rs`). An iterator loop
   step completes once, after its last expected iteration, so its step-level `set` runs once, against the
   loop's aggregate result, once per entry into the loop (`complete_iteration`,
   `orchestrate-core/src/state.rs`). A `mode: cursor` loop is different: when its claim finds no more
   work, the orchestrator marks the step completed and routes its arcs in the same pass, before the
   step's completion has a completion event id, which step-level `set` requires. The cursor step's
   own arc conditions and `set`, and the successor commands built in that pass, therefore do not see
   its step-level `set` values (`orchestrate-core/src/orchestrator.rs`).
2. `next` arc `when` conditions are then evaluated, with the producing step's result exposed as
   `output`. In exclusive mode the first matching arc wins.
3. The `set` of each selected arc is rendered and applied to the context built for that arc's destination
   step (`orchestrate-core/src/orchestrator.rs`). Unlike step-level `set`, arc `set` is not written as a
   `ctx.updated` event, so it reaches the destination command built in that pass. Later iterations of a
   sequential loop step, and the body and later claim commands of a cursor loop, are built from the
   execution context, which does not carry the arc's values; use step-level `set` for a value that
   they must see. A join step, which has more than one upstream arc, waits until its upstreams are
   done. A join without a `loop` is then dispatched once, from one incoming transition, and the other
   incoming arcs are skipped before their `set` is applied, so it receives at most one incoming arc's
   `set`, not a merge. A join that has a `loop` is not recorded as dispatched, so more than one
   matching incoming arc can enter it in the same pass. Branches should publish values that a join
   needs with step-level `set`. Arc `set` is rendered without the
   `output` alias, so `{{ output.x }}` in an arc's `set` does not read the producing step's result; use
   the step name, such as `{{ search.data.x }}` for a single-tool step (see [Inputs and
   `output`](#inputs-and-output)), or a value that step-level `set` already wrote. If the destination
   step is skipped by its own `when` guard, the orchestrator carries that context, including the arc's
   `set` values, on to the next step it reaches along the skipped step's transitions.

In a tool pipeline, an item's `set` is rendered after the item runs, with the item's raw result data as
`output`, and merged into the pipeline's running context for later items. Policy rules are checked in order,
the first matching rule applies, and they see `output` as
`{status, data, error: {retryable: false}}`. When the pipeline succeeds, including when a rule
stops it with `do: break`, the policy-rule `set` values are returned to the orchestrator in
`_context_updates`. A `set` template that fails to render fails the pipeline (noetl/tools
`src/tools/task_sequence.rs`).

The orchestrator reads `_context_updates` from the top level of the result data it holds for each completed
step and applies them with the same scope stripping. These values are not written as `ctx.updated` events:
on every pass the orchestrator re-reads them from all completed steps, in no defined order, and applies them
after the step-level `set` values (`orchestrate-core/src/orchestrator.rs`). A pipeline's policy `set` can
therefore overwrite a later step-level `set` of the same key, and when two pipelines write the same key the
winner is not defined.

When the server keeps the pipeline's result as a reference summary (`NOETL_REFS_IN_STATE`, default
`true`), that summary is the summarized tool result placed under a `data` key, so `_context_updates`
is one level down and the orchestrator does not find it (`src/handlers/events.rs`; noetl/worker
`src/executor/command.rs`). Policy `set` values from such a pipeline are then not applied to later steps.
They are applied when the pipeline result is inline, or when references are resolved inline with
`NOETL_REFS_IN_STATE=false`. For an iterator loop step, the aggregate result is a list, so a looped
pipeline's `_context_updates` are not applied.

If a `set` template fails to render in the orchestrator, it logs a warning and uses the unrendered value.

### Inputs and `output`

- `input` is a tool key. The tool spec accepts `input` as an alias of `args`, and `input` is the form
  playbooks should write (`orchestrate-core/src/playbook.rs`). A step's own keys are `step`, `desc`,
  `spec`, `when`, `args`, `vars`, `set`, `loop`, `tool`, and `next`; in distributed execution,
  a step-level `input` is an unknown key and is ignored. Step-level `vars` is parsed but ignored, and the
  parser suggests step-level `set` instead (`orchestrate-core/src/parse.rs`).
- Where the orchestrator binds `output` (step-level `set` and arc `when`), `output` is the completing
  step's unwrapped result data. When that data is an object without a `data` key, the orchestrator adds
  `data` pointing at the same object, so `output.data.x` and `output.x` both resolve
  (`output_namespace`, `orchestrate-core/src/orchestrator.rs`). A result kept as a reference summary
  is different: the summary is the summarized tool result, which already has a `data` key, so for a
  single-tool step `output.data.x` reads the tool's field `x` while `output.x` does not. The same
  nesting applies to the step-name binding, such as `{{ search.data.x }}`. For a completed iterator loop step, the
  result is the list of per-iteration `command.completed` results in arrival order, which normally carry
  `command_id` and `status` rather than the iteration's tool output (`orchestrate-core/src/state.rs`;
  noetl/worker `src/executor/command.rs`). The runtime does not add `output.ref` or `output.error`
  to `output`.

### References

- When a result is stored by reference and the server keeps that reference in execution state
  (`NOETL_REFS_IN_STATE`, default `true`), the step's binding carries the locator accessors `_ref`,
  `_store`, and `_uri` next to a bounded summary of the result, for the fields the reference has
  (`with_ref_accessors`, `src/handlers/events.rs`, `src/config/app.rs`). Templates read the reference as
  `{{ <step>._ref }}`, and a step-level `set` can copy it with `{{ output._ref }}` when the completing
  step's kept summary carries it.
- Nothing enforces the `_ref` naming rule. The server does not check that a key ending in `_ref` receives
  a reference, or that other keys do not.
- Step-level and arc-level `set`, `when`, and loop `in:` are rendered by the orchestrator. For a result
  the server holds only as a reference summary, they see that summary, not the stored payload
  (`orchestrate-core/src/orchestrator.rs`, `orchestrate-core/src/commands.rs`).
- Tool inputs are not always hydrated either. The orchestrator renders most single-tool configuration itself,
  against the summary. It leaves a template for the worker to render only for the `http`, `python`,
  `postgres`, `duckdb`, `ducklake`, `shell`, `script`, and `snowflake` kinds, and only when the
  whole value is one `{{ search.offers }}`-style expression, optionally with `| default({})` or `| default([])`,
  and the value is not under `kind`, `timeout`, `retry`, `auth`, `sink`, or `on_provider_error`.
  Mixed strings, other filters, `ctx.` or `workload.` paths, a bare `{{ step }}`, and loop iteration
  commands are rendered from the summary. This reference deferral is also off when
  `NOETL_ATOMIC_ITEM_CONTEXT` is `true` (default `false`). `{{ keychain.* }}` templates are left for
  the worker separately (`build_tool_command`, `orchestrate-core/src/commands.rs`,
  `src/config/app.rs`). A
  pipeline's `input`, `command`, `set`, and `spec` are passed to the worker unrendered. Before
  rendering, the worker decides from the command input whether an upstream reference needs its full payload,
  and resolves it when it does; a reference that fails to resolve is left as the summary (noetl/worker
  `src/executor/command.rs`).
- There is no `resolve` tool kind. To load a stored result explicitly, use a `kind: artifact` step with
  `action: get` and `input.result_ref`, for example `result_ref: "{{ search._ref }}"`. The server rejects
  `resolve`, `result_fetch`, and `provider` as unknown tool kinds when a playbook is registered
  (`src/services/catalog.rs`, `orchestrate-core/src/playbook.rs`). See the
  [Artifact Tool](../reference/tools/artifact_tool.md) reference.

### Parallel writes

Because `set` writes into one flat context, and step-level `set` values are folded latest-wins by
completion order, two parallel branches, or a step that completes again on a later pass, can `set` the same
bare key, and the completion applied last wins among step-level `set` values. Policy `set` values from
pipelines are re-applied on every pass, as described above. The platform does not merge these writes.

## Python-era DSL assignment and reference specification

Every section from here to the end of the page is the original specification written for the Python-era
platform, which was removed in noetl/noetl `25bef859` (2026-08-30).

# NoETL DSL Assignment and Reference Specification

Version: March 2026  
Status: Development Reference for Assignment, Scope, and Reference Handling

## 1. Purpose

This document defines the behavior of `set`, scope mutation, and reference-only value propagation in the NoETL DSL.

The goal is to make assignment and downstream retrieval unambiguous for development, validation, and agentic AI generation.

## 2. Assignment Model

`set` is the only author-facing mutation mechanism.

It is used to:

- write workflow-scoped values into `ctx`
- write step-scoped values into `step`
- write loop-scoped values into `iter`
- transfer references between boundaries
- prepare values for later workflow steps
- update local state between tool items inside a composite tool program

`set` is not nested under `spec`.

Correct:

```yaml
set:
  ctx.page_ref: "{{ output.ref }}"
```

Incorrect:

```yaml
spec:
  set:
    ctx.page_ref: "{{ output.ref }}"
```

## 3. Scope Model

### 3.1 workload

Immutable execution input.

### 3.2 ctx

Workflow-scoped mutable shared state.

### 3.3 step

Current workflow-step local mutable state.

### 3.4 iter

Current loop-iteration local mutable state.

### 3.5 input

Boundary-local input binding.

### 3.6 output

Boundary-local observable result object.

## 4. output Structure

Author-facing `output` is the complete visible result envelope.

Use:

- `output.status`
- `output.data`
- `output.ref`
- `output.error`

Optional kind-specific metadata may be exposed, for example:

- `output.http.status`
- `output.meta`
- `output.context`

`result` is not used in author-facing DSL expressions.

## 5. Assignment Forms

Preferred flat assignment form:

```yaml
set:
  ctx.user_ref: "{{ output.ref }}"
  step.retry_count: "{{ (step.retry_count | int) + 1 }}"
  iter.page: "{{ (iter.page | int) + 1 }}"
```

Nested assignment forms may be normalized by tooling, but flat scoped paths are preferred for validation and generation.

## 6. Assignment Timing

`set` may appear:

- at workflow-step level
- inside tool item policy branches
- after a tool item completes successfully or unsuccessfully
- between tool items in a composite tool program before the next item executes

This allows composite `tool` lists to behave as local state machines while using the same assignment model as step-to-step orchestration.

Example:

```yaml
tool:
  - name: fetch_page
    kind: http
    spec:
      policy:
        rules:
          - else:
              then:
                do: continue
                set:
                  iter.has_more: "{{ output.data.meta.page < output.data.meta.totalPages }}"
                  iter.page_count: "{{ (iter.page_count | int) + 1 }}"

  - name: maybe_continue
    kind: noop
    spec:
      policy:
        rules:
          - when: "{{ iter.has_more | string | lower == 'true' }}"
            then:
              do: jump
              to: fetch_page
```

## 7. Cross-Step Data Propagation

Cross-step data propagation uses `set`, not `next.arcs[].args`.

There are two valid forms:

### 7.1 Step-level publication

Use step-level `set` when the value should be published regardless of which arc is taken.

```yaml
set:
  ctx.stats_ref: "{{ output.ref }}"
  ctx.total_pages: "{{ output.data.total_pages }}"
```

### 7.2 Transition-scoped publication

Use `next.arcs[].set` when the value should be written only if a specific transition is selected.

```yaml
next:
  spec:
    mode: exclusive
  arcs:
    - step: validate
      set:
        ctx.validation_ref: "{{ output.ref }}"
```

### 7.3 Consumer binding

Consumer steps bind published values through `input`.

```yaml
input:
  stats_ref: "{{ ctx.stats_ref }}"
  total_pages: "{{ ctx.total_pages }}"
```

### 7.4 Ordering

If both step-level `set` and `next.arcs[].set` are present, execution order is:

1. the current step or tool program completes
2. step-level `set` is applied
3. `next` arc conditions are evaluated
4. selected arc-level `set` is applied
5. destination step is scheduled

## 8. Reference Assignment Rules

### 8.1 _ref naming rule

Any variable receiving an unresolved reference must end with `_ref`.

Correct:

```yaml
set:
  ctx.records_ref: "{{ output.ref }}"
```

Incorrect:

```yaml
set:
  ctx.records: "{{ output.ref }}"
```

### 8.2 Hydrated data rule

Hydrated payload data must not be stored in `_ref` variables.

Correct:

```yaml
set:
  ctx.records: "{{ output.data }}"
```

Incorrect:

```yaml
set:
  ctx.records_ref: "{{ output.data }}"
```

### 8.3 Validation rules

- `_ref` targets require reference objects
- non-`_ref` targets must not receive unresolved references
- steps must not dereference `*_ref` payload internals directly

## 9. Reference Object Contract

A reference object must explicitly specify how data is retrieved.

Required semantic fields:

- `type` — store type
- `locator` — store-specific lookup details
- `auth_reference` — credential or keychain reference needed to access the data, when required
- `meta` — integrity and metadata fields

Example:

```yaml
output:
  ref:
    type: object_store
    locator:
      bucket: "noetl-results"
      key: "exec/123/page-4.json"
      region: "us-west-1"
    auth_reference: "keychain/results_store"
    meta:
      content_type: "application/json"
      bytes: 1048576
      sha256: "..."
      ttl: "24h"
```

This contract must make the following clear:

- where the data lives
- what channel, protocol, or transport is used to retrieve it
- which credential reference is needed
- how integrity and content metadata are validated

## 10. Reference Resolution

To access full payload content from a reference, a step must call a resolver-capable tool.

:::note[Not implemented as written]
There is no `resolve` tool kind on server v3.165.5. The server refuses it as
`unknown tool kind 'resolve'`, and tools v4.7.3 registers no such tool. The
`result_fetch` tool exists in tools, but the server does not accept it as a step kind
(`ToolKind`, `orchestrate-core/src/playbook.rs`).
:::

Example:

```yaml
- step: resolve_stats
  input:
    stats_ref: "{{ ctx.stats_ref }}"
  tool:
    kind: resolve
    input:
      ref: "{{ input.stats_ref }}"
  set:
    step.stats: "{{ output.data }}"
```

Direct dereference of remote payload content from `ctx.stats_ref` in templates is invalid.

## 11. Parallel Safety

In parallel execution:

- `iter.*` writes are isolated to the current iteration
- `step.*` writes are isolated to the current step execution
- `ctx.*` writes require deterministic merge behavior or explicit platform support

## 12. Authoring Rules for AI Refactoring

AI-generated changes must follow these rules:

1. Replace legacy `args` with `input`
2. Replace legacy `outcome` with `output`
3. Replace legacy payload access through `result` with `output.data`
4. Replace legacy reference access through `result_ref` with `output.ref`
5. Replace `set_ctx` and `set_iter` with `set`
6. Remove `next.arcs[].args` and use step-level `set` or `next.arcs[].set`
7. Preserve `_ref` suffixes for unresolved references
8. Insert explicit resolver steps when downstream payload hydration is required
9. Use `input`, `output`, and `set` consistently inside composite tool programs as well as across workflow steps

## 13. Summary

The required author-facing model is:

- `input` for received values
- `output` for produced values
- `set` for mutation and propagation
- `_ref` suffix for unresolved references
- explicit resolver calls for reference hydration

This model must be enforced consistently so that development and AI-driven refactoring remain unambiguous.
