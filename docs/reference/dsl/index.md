---
sidebar_position: 1
title: NoETL DSL
description: The NoETL playbook DSL (noetl.io/v2) as the server parses and runs it today.
---

# NoETL DSL Reference

A NoETL playbook is a YAML document with `apiVersion: noetl.io/v2` and `kind: Playbook`.
This page describes the DSL **as the code implements it**. It was checked against
noetl/server v3.165.5 (`orchestrate-core`, unchanged in substance since v3.161.2),
noetl/worker v6.19.2, noetl/tools v4.7.3 and noetl/cli v6.4.5.

- **Exact grammar:** the [Generated DSL reference](./generated/) is rendered from the
  Rust types the server parses with. When this page and the generated pages disagree
  about field shape, the generated pages win. Tool-kind admission, including which
  kinds are retired and the replacement hint, is
  [Generated: Tool kinds](./generated/tool-kinds), from noetl/server v4.10.0
  ([`111c8bcd`](https://github.com/noetl/server/commit/111c8bcd8c1313c925498feec44d4f910edc4bfa)).
- **Long form:** [The NoETL Book](https://book.noetl.dev), Chapters 4 to 7, explains every
  construct with examples that CI runs or validates.
- A running server reports the grammar it serves at `GET /api/dsl/version`.

:::warning[Older pages in this section]
Several pages in this section (the "v10" step spec, the formal and detailed
specifications, the execution model, the mental model and the patterns comparison)
were written as **design documents** for the retired Python runtime or for features
that were never built. They use names that the current runtime does not have, such as
`set_ctx`, `set_iter`, `outcome`, `_prev`, `step.spec.policy.admit`, a root `executor:`
block and `event.name == 'step.done'`. Each of those pages now carries a notice saying
what differs. Use this page and the generated reference for what runs today.
:::

## A minimal playbook

This playbook is valid on the server and runs the same way on the local runtime
(`noetl run`):

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: hello
  path: examples/hello
workload:
  who: world
workflow:
  - step: start
    tool:
      kind: rhai
      code: |
        "hello, {{ workload.who }}"
    next:
      - step: report
  - step: report
    tool:
      kind: noop
```

## Top-level keys

From `Playbook` in `orchestrate-core/src/playbook.rs`:

| Key | Required | What it is |
|---|---|---|
| `apiVersion` | yes | Must be exactly `noetl.io/v2`; anything else is refused |
| `kind` | yes | Must be exactly `Playbook` |
| `metadata` | yes | `name` (required), `path`, `description`, `labels`, plus any extra keys (for example `version`, `expose.mcp`, `expose.agent`, `catalog.hot_reload`) |
| `workflow` | yes | The list of steps |
| `workload` | | Input defaults; a request payload overrides them |
| `keychain` | | Credential declarations: `name` plus provider fields |
| `workbook` | | Named reusable tools, referenced with `tool: {kind: workbook, name: ...}` |
| `vars` | | Parsed, but nothing on the server reads it |

There is **no** `executor:` key in the server grammar. The local runtime (CLI) accepts
an `executor:` block for its own capability checks; the server ignores it.

## Steps

A step is one named unit that runs a tool and then says where to go next
(`Step` in `orchestrate-core/src/playbook.rs`):

| Key | Required | What it is |
|---|---|---|
| `step` | yes | The name. Unique in the playbook; `next` targets refer to it |
| `tool` | yes (server) | One tool (`{kind: ..., ...}`) or an ordered list of tools |
| `desc` | | A description |
| `when` | | Enable guard, checked when an arc is about to dispatch the step |
| `next` | | Where control goes after the step completes |
| `loop` | | Run the step once per item of a collection |
| `set` | | Values written into the execution context when the step completes |
| `args` | | Input arguments merged into the step's dispatch context |
| `spec` | | `next_mode`, `timeout`, `on_error` (see the warning below) |
| `vars` | | Parsed; nothing on the server reads it (the local runtime does) |

The server's validator (`validate_playbook`, `src/playbook/parser.rs`) also requires:

- **one step named `start`**: every execution begins there, wherever it sits in the list;
- unique step names, and every `next` target must exist;
- **no `case:` blocks**: they are refused with a message pointing to `step.when` and
  `next[].when`;
- every `tool.kind` must be a known kind the server admits. Server v4.0.0 rejects a
  retired kind (`iterator`, `playbooks`, `secrets`, `snowflake_transfer`, `gateway`,
  `gcs`) with the hint from `ToolKind::retirement()`. A gated kind (`mcp`, `agent`) is
  refused unless its flag is the exact string `true` (from server v4.10.0, also `1`,
  `yes` or `on`, trimmed, any case; [server#639](https://github.com/noetl/server/pull/639)), and the error names the flag
  (`ToolKind::admission_error` in `orchestrate-core/src/playbook.rs`).

There is no special `end` step. A step with no `next` ends its branch.

## Tool kinds

Admission below matches [Generated: Tool kinds](./generated/tool-kinds) from server
v4.10.0 (`tool_kinds` in `orchestrate-core/schema/dsl-manifest.json`, produced by
`ToolKind::retirement()` and `ToolKindGates`). Retirement landed in v4.0.0. The rest
of this page was checked against server v3.165.5.

The generated grammar's `ToolKind` list is the JSON Schema at that commit. That schema
names the kinds advertised under the default gates. Gated and retired kinds are on the
tool-kinds page.

Enabled with the default gates (every gate closed): `artifact`, `container`, `duckdb`,
`ducklake`, `http`, `nats`, `noop`, `playbook`, `postgres`, `python`, `rhai`, `script`,
`shell`, `snowflake`, `subscription`, `task_sequence`, `transfer`, `wasm`, and
`workbook`.

`mcp` and `agent` are flag-gated, not retired. Both default to off. From server
v4.10.0, `1`, `true`, `yes` or `on` (trimmed, any case) opens the gate; any other
value leaves it closed ([server#639](https://github.com/noetl/server/pull/639)). Before v4.10.0, only the exact string `true`
opened it.

| Kind | Server flag | Default | Worker |
|---|---|---|---|
| `mcp` | `NOETL_TOOL_KIND_MCP` | off | Any worker, once the server admits it |
| `agent` | `NOETL_TOOL_KIND_AGENT` | off | Also needs `NOETL_WORKER_AGENT_TOOL=true` (default off) |

Retired, and rejected at registration with no override:

| Kind | Replacement |
|---|---|
| `iterator` | use `loop:` on the step |
| `playbooks` | use `kind: playbook` |
| `secrets` | use a `keychain:` entry |
| `snowflake_transfer` | use `kind: transfer` |
| `gateway` | use `kind: http` |
| `gcs` | no worker implements it; no direct replacement |

Pages for each kind are in the [tools overview](/docs/reference/tools/). The
[generated tool-kinds page](./generated/tool-kinds) is this admission table, including
`retired` and the replacement hint.

## `next`: four forms

`NextSpec` accepts four shapes, tried in this order:

| Form | Example | What the server takes |
|---|---|---|
| a step name | `next: report` | always that step |
| a list of names | `next: [a, b]` | all of them, in parallel |
| a list of targets | `next: [{step: a, when: ...}, {step: b}]` | by mode, **exclusive** by default |
| a router | `next: {spec: {mode: inclusive}, arcs: [{step: a, when: ..., set: {...}}]}` | by mode, **exclusive** by default |

- **exclusive** takes the first target whose `when` is true or absent; **inclusive** takes
  every one. A router reads its mode from `next.spec.mode`; a list of targets reads it from
  the step's `spec.next_mode`. Any value other than `inclusive` means exclusive.
- A target may carry `args` (merged as-is); a router arc may carry `set` (rendered).

:::note[On the local runtime]
At CLI v6.4.x the forms "a step name" and "a list of names" are ignored locally and the run
stops after the step. Use targets or a router for playbooks that must also run locally.
:::

## Conditions and the names templates can see

The server renders templates with minijinja (Jinja2 syntax). An undefined name renders
as an empty string, so a guard on a misspelt name is **false**. A rendered value counts
as false when it is empty or one of `false`, `0`, `no`, `none`, `null`, `off`, `{}`, `[]`
(`evaluate_condition`, `orchestrate-core/src/template.rs`).

| Name | Where | What it is |
|---|---|---|
| `workload.<key>`, or plain `<key>` | everywhere | the merged workload |
| `<step>.<field>`, `<step>.data.<field>` | everywhere | a completed step's result data |
| `steps.<step>` | everywhere | a completed step's full result envelope |
| `<key>`, `ctx.<key>` | everywhere | values written by `set:` |
| `output.<field>` | a step's `set:` and its `next` arcs | that step's result |
| `iter.<iterator>`, `<iterator>`, `_index`, `_total` | inside a `loop` body | the current item |
| `event.name` | the `next` arcs of a **loop** step only | always `loop.done` |
| `keychain.<alias>.<field>` | rendered on the worker | a credential field |
| `execution_id`, `path`, `version` | everywhere | the execution's identity |

Arc guards are evaluated after the step completes, so they route on its result:

```yaml
- step: check
  tool:
    kind: http
    method: GET
    url: "{{ workload.api_url }}/jobs/{{ workload.job_id }}"
  next:
    spec: { mode: exclusive }
    arcs:
      - step: done
        when: "{{ output.data.state == 'finished' }}"
      - step: wait_and_retry
```

An `http` result is `{status_code, headers, data, body}`, with the parsed response under
`data` (`build_response_data`, `tools/src/tools/http.rs`), so a response field is
`output.data.<field>`. A `rhai` result is the value the script returns.

There is no `step.done` or `step.failed` event to route on. A step whose command fails
does **not** follow its `next` arcs: the execution ends `FAILED` once nothing else is
running (`orchestrator.rs`).

## Passing values between steps

Use `set:` on the server. Its keys may carry a `ctx.`, `iter.` or `step.` prefix, which is
stripped, and the values are persisted as a `ctx.updated` event:

```yaml
- step: start
  tool: { kind: rhai, code: "#{ total: 42 }" }
  set:
    ctx.total: "{{ output.total }}"
  next: [{ step: report }]
- step: report
  tool: { kind: rhai, code: "\"total is {{ total }}\"" }
```

Step `vars:` and root `vars:` are parsed and ignored by the server. The local runtime does
the opposite: it honours step `vars:` and ignores `set:`. No single mechanism works on both
today.

## Loops

```yaml
- step: fetch_each
  loop:
    in: "{{ workload.ids }}"
    iterator: id
    spec:
      mode: parallel        # sequential (default) | parallel | cursor
  tool:
    kind: http
    method: GET
    url: "{{ workload.api_url }}/items/{{ iter.id }}"
  next:
    - step: summarize
      when: "{{ event.name == 'loop.done' }}"
```

- `mode` goes under `loop.spec`. A `mode:` written directly under `loop:` is ignored and the
  loop runs sequentially.
- `parallel` dispatches every item at once. `loop.spec.max_in_flight` is parsed but **nothing
  reads it**, so it does not throttle anything.
- The step's result is the list of iteration results, in completion order.
- `cursor` mode replaces `in:` with a `cursor.claim` query that leases rows until it returns
  none; `spec.frame` sizes each claim.
- The local runtime ignores `loop:` and runs the step once.

## Ordered tool lists, and the retry that works

A `tool:` list runs its items in order on **one worker, as one command** of kind
`task_sequence`. Label each item with `name:` (flat) or a one-key map (nested). Later items
read earlier results by label (`{{ fetch.data.value }}`). An item may carry `args`/`input`,
`set` (rendered with `output`) and `spec.policy.rules`:

```yaml
tool:
  - name: call_api
    kind: http
    method: GET
    url: "{{ workload.api_url }}/report"
    spec:
      policy:
        rules:
          - when: "{{ output.status == 'error' and _attempt < 3 }}"
            then: { do: retry, delay: 2, backoff: exponential }
          - when: "{{ output.status == 'error' }}"
            then: { do: fail }
          - else:
              then: { do: continue, set: { report_ok: true } }
```

- `do` is `continue`, `retry`, `jump` (with `to: <label>`), `break` or `fail`; an unknown
  or missing `do` means `continue`.
- `retry` defaults to 3 attempts and `backoff: none`, which does not wait between tries.
  `delay` (default 1 s) applies only with `linear`, `exponential` or another backoff value.
- Policies run only on items of a tool list; on a single tool they are ignored.
- A rule sees `output` (`status`, `data`, `error`) and `_attempt`. There is no `outcome`
  and no `_prev`.
- A rule's `then.set` writes values forward. `set_ctx` and `set_iter` do not exist.

Source: `tools/src/tools/task_sequence.rs` (noetl/tools v4.7.3). The local runtime cannot
parse a tool list.

:::warning[Parsed but not applied]
`spec.on_error`, `spec.timeout`, `tool.eval` and the tool library's `retry` setting are
accepted by the parser and have **no reader** in the server, worker or tools. A failed step
fails. Use `spec.policy.rules` in a tool list, or a back-edge with a counter, to retry.
:::

## See also

- [Playbook Structure](./playbook_structure)
- [Generated: Grammar](./generated/grammar) and [Tool kinds](./generated/tool-kinds)
- [Tools Reference](/docs/reference/tools)
- The NoETL Book: [Anatomy of a Playbook](https://book.noetl.dev/ch04-00-anatomy-of-a-playbook.html),
  [Control Flow](https://book.noetl.dev/ch06-00-control-flow.html)
