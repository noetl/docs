# NoETL DSL Assignment and Reference Specification

:::caution[Python-era specification]
The sections from [Python-era DSL assignment and reference specification](#python-era-dsl-assignment-and-reference-specification)
to the end of the page are a development reference written for the Python-era platform, which noetl/noetl
removed in `25bef859` (2026-08-30). [DSL assignment and references on the Rust
platform](#dsl-assignment-and-references-on-the-rust-platform) describes the current behavior.
:::

## DSL assignment and references on the Rust platform

Checked on 2027-01-01 against noetl/server v4.11.10 (`209d6b1d`), noetl/worker v7.1.1 (`a46e2fe8`), and
noetl/tools v6.6.0 (`293bdd18`, pinned by worker v7.1.1) and v6.7.0 (`8e1fbe8b`). File paths below are in
noetl/server unless another repository is named. This section covers distributed execution on the server
and worker. PostgreSQL `noetl.event` is the authoritative event store.

The orchestrator, `orchestrate-core`, renders step-level and arc-level `set`.

### Where `set` is read

- A step can have `set`, and so can a router arc (`next.arcs[]`). Both take a map of assignment keys to
  values (`orchestrate-core/src/playbook.rs`).
- A step's `spec` has no `set` key; `spec.set` is ignored (`orchestrate-core/src/parse.rs`,
  `STEP_SPEC_KEYS`).
- A step whose `tool` is a list runs as a `task_sequence` in noetl/tools. Its items can carry `set`, and
  an item's `spec.policy.rules` can carry `then.set` (noetl/tools `src/tools/task_sequence.rs`).

### Scopes

The orchestrator does not keep separate stores for `ctx`, `step`, and `iter`. For step-level and arc-level
`set`, it strips a leading `ctx.`, `iter.`, or `step.` and writes the remaining name into one flat execution
context (`apply_set_mutations`, `orchestrate-core/src/state.rs`). So `ctx.page`, `iter.page`, and
`step.page` all write the same variable, `page`.

Inside a tool pipeline, `task_sequence` writes a dotted key as a nested object in the pipeline's running
context (`set_nested_var`, noetl/tools `src/tools/task_sequence.rs`).

### When `set` runs

**Step level.** For a plain step that has completed, the orchestrator renders its `set` against the
completion context, with the step's result exposed as `output`, before it evaluates the step's `next`
arcs. The rendered values are recorded as a `ctx.updated` event, and rebuilding the context keeps the
latest value for each variable (`orchestrate-core/src/orchestrator.rs`, `orchestrate-core/src/state.rs`).

**Arc level.** When the orchestrator follows a selected router arc, it renders that arc's `set` and applies
it to the context it builds for the transition (`orchestrate-core/src/orchestrator.rs`). Arc `set` is not
recorded as a `ctx.updated` event, so use step-level `set` for values that later steps need. The
orchestrator does not add the `output` alias when it renders arc `set`.

If a step-level or arc-level `set` template fails to render, the orchestrator logs a warning and uses the
unrendered value.

**Tool pipelines.** An item's `set` is applied after the item runs and updates only the pipeline's running
context. A policy rule's `then.set` updates that context too, and can also affect later steps: on each pass,
if a completed step's result data has a top-level `_context_updates` map, the orchestrator applies that map
to the execution context after the step-level `set` values (noetl/tools `src/tools/task_sequence.rs`;
`orchestrate-core/src/orchestrator.rs`).

### Inputs and `output`

- Put bindings in the tool's `input`. The tool spec accepts `input` as an alias of `args`
  (`orchestrate-core/src/playbook.rs`). A step-level `input` is ignored, and step-level `vars` is parsed but
  ignored (`orchestrate-core/src/parse.rs`).
- In step-level `set` and in the arc `when` conditions of a completed step, the orchestrator binds
  `output` from that step's result. It does not add the `output.ref` field from the specification below
  (`output_namespace`, `orchestrate-core/src/orchestrator.rs`).

### References

A result larger than the worker's inline budget can be stored by reference. By default
(`NOETL_REFS_IN_STATE=true`), the server keeps a bounded summary of such a result in execution state and can
add the locator accessors `_ref`, `_store`, and `_uri` to it (`with_ref_accessors`,
`src/handlers/events.rs`, `src/config/app.rs`). When the accessor is present, read it as `{{ search._ref }}`,
where `search` is the name of the producing step.

The orchestrator renders step-level and arc-level `set`, `when`, and loop `in:` against that summary, not
the stored payload. The server does not enforce the `_ref` naming rule from the specification below.

To load a stored result explicitly, use a `kind: artifact` step:

```yaml
- step: load_full_result
  tool:
    kind: artifact
    action: get
    input:
      result_ref: "{{ search._ref }}"
```

There is no `resolve` tool kind. The server rejects `resolve`, `result_fetch`, and `provider` as unknown
tool kinds when a playbook is registered (`src/services/catalog.rs`, `orchestrate-core/src/playbook.rs`).
See the [Artifact Tool](../reference/tools/artifact_tool.md) reference and
[Reference-only event results on the Rust
platform](./reference-only-event-results-prd.md#reference-only-event-results-on-the-rust-platform).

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
