---
sidebar_position: 3
title: Local and Server Dialects
description: How the playbook language of the local CLI runtime (cli v6.4.5) differs from the server's (v3.165.5)
---

# Local and Server Dialects

The same YAML file can be run two ways:

- **locally**, by `noetl run <file> -r local`, which uses the CLI's own interpreter
  (`src/playbook_runner.rs` and the `noetl-executor` crate in cli v6.4.5);
- **on a server**, by registering it and running it with `-r distributed`, where server
  v3.165.5 checks and plans it and workers run each tool (noetl-tools 4.7.x).

The two runtimes read the playbook differently. This page lists the differences as of
those versions. Whether they should be unified, and in which direction, has not been decided.
This page describes the current behaviour only; it does not recommend either dialect.

Every row was checked against the code at those versions. The local rows were also checked
by running small playbooks with a locally built `noetl` 6.4.5. The server rows were checked
with the server's validator (`POST /api/dsl/validate`).

:::info[Later CLI releases (through v9.28.0)]
The tables below are the historical `cli v6.4.5` vs `server v3.165.5` snapshot. The 9.x
CLI releases expanded local execution to support `postgres` (`v9.3.0`), `subscription`
(`v9.15.0`; Pub/Sub `publish`/`extend` `v9.21.0`), `wasm` (`v9.21.0`), `python`
(`v9.25.0`), `loop:` (sequential; `cursor` is refused), `set:`, single-tool
`workbook`, tool lists (`spec.policy` is refused at load), `keychain:`, MiniJinja
expressions, and the local-CLI-only
[`kind: object_store`](/docs/reference/tools/object_store) tool (`v9.28.0`). See
[Local-only kinds](/docs/reference/tools/#local-only-kinds) for current `v9.28.0`
CLI-only kinds.
:::

## Structure

| Topic | Local (cli v6.4.5) | Server (v3.165.5) |
|---|---|---|
| First step | `--target`/`-t` if given, else `executor.spec.entry_step`, else the **first step in the list** | Must be a step named **`start`**; a playbook without one is refused |
| `tool` on a step | Optional. A step without a tool only routes | **Required** on every step |
| Tool as a list (ordered items) | Refused: the file does not parse | Runs as one `task_sequence` command, with policy rules |
| Step named `end` | Skipped, as a no-op | No special meaning; a step with no `next` ends its branch |
| `case:` blocks | Run (see below) | **Refused**: `'case' blocks are not allowed in canonical format` |
| `loop:` | Parsed and **ignored**: the step runs once | Runs: `sequential`, `parallel` or `cursor` under `loop.spec.mode` |
| Step `when:` guard | Supported | Supported |
| `executor:` section | `profile` and `requires` are checked against local capabilities | Not read |

## Routing with `next`

| Form | Local | Server |
|---|---|---|
| A step name, `next: report` | **Ignored**: the run stops after the step | That step |
| A list of names, `next: [a, b]` | **Ignored** | All of them, in parallel |
| A list of targets, `next: [{step: a, when: …}, {step: b}]` | Runs; exclusive unless `spec.next_mode: inclusive` | Runs; exclusive unless `spec.next_mode: inclusive` |
| A router, `next: {spec: {mode: …}, arcs: [...]}` | Runs | Runs |
| Legacy items `{when, then: [...]}` and `{next: [...]}` inside a list | Run | Accepted by the validator; how the server routes them was not checked |

A `case:` entry routes locally only in its mapping form, `then: {next: [...]}`. The list
form, `then: [{step: x}]`, parses, but it routes nowhere: the condition matches and the
run stops (`ThenBlock` is an untagged enum whose first variant accepts any value). An
`else:` list on a case entry runs when that entry's condition is false.

## Passing values between steps

| Mechanism | Local | Server |
|---|---|---|
| Step `vars:` | Honoured: `{{ vars.<key> }}`, and `result.<path>` reads the step's JSON result | Parsed and **ignored** |
| Step or arc `set:` | Parsed and **ignored** | Writes `ctx`; later steps read `{{ <key> }}` or `{{ ctx.<key> }}` |
| A step's result in a later step | `{{ <step>.result }}`, the whole result as a string | `{{ <step>.<field> }}`; values keep their JSON type |
| Arc `args:` | Set as `{{ args.<key> }}` | Merged as they are |
| Step `input:` | Rendered into `{{ input.<key> }}` | Tool input; for `python` the keys become globals |

So no single mechanism passes a value between steps on both runtimes today.

## Templates and conditions

| Topic | Local | Server |
|---|---|---|
| Engine | Token substitution of `{{ name }}`, optionally with one filter | minijinja (Jinja2 syntax) |
| Expressions inside `{{ }}` | Not evaluated; `{{ 1 + 1 }}` is left as it is | Evaluated |
| Filters | `lower`, `upper`, `trim`, `default` | The minijinja set, plus NoETL's own |
| Unknown name | The token is left in the output, verbatim | Renders as an empty string |
| Value types | Every variable is a string | JSON types are kept |
| Conditions | `==`, `!=`, `in`, `not in`, `not`, `and`, `or`, truthiness; Rhai via `rhai:` | Any Jinja expression; then truthiness |
| Workload keys | `{{ workload.<key> }}`; `--set`/`--payload` keys also as `{{ <key> }}` | `{{ workload.<key> }}` and `{{ <key> }}` |

## Tools

| Topic | Local | Server and worker |
|---|---|---|
| Kinds | `shell`, `http`, `playbook`, `duckdb`, `auth`, `sink`, `rhai`, `provider`, `agent`, `mcp`, `noop`; any other kind is refused at load | [Generated: Tool kinds](/docs/reference/dsl/generated/tool-kinds) (server v4.10.0). Retired kinds (`iterator`, `playbooks`, `secrets`, `snowflake_transfer`, `gateway`, `gcs`) are rejected. `mcp` and `agent` are flag-gated and off by default. `provider` is refused by the server. |
| `workbook` | Refused | Supported |
| `python`, `postgres`, `snowflake`, `transfer`, `container`, `nats`, … | Refused | Supported (see the tool pages) |
| `shell` | `cmds:`, a string or a list | `command:`, one string run with `sh -c`; `cmds` is not read |
| `http` | `method`, `url`, `headers`, `params` (strings), `body` (string), `auth` | Adds `json`, `form`, `timeout_seconds`, `follow_redirects`, `response_type` |
| `duckdb` | `db`, `query`, `params` (strings) | `db_path`, `query`/`command`, `params`, `as_objects` |
| `playbook` | `path` (a file relative to the parent), `input`/`args`, `return_result`, `result_step` | `path` or `catalog_id`, `version`, `input`, `return_step`, `return_result`, `result_step`, `timeout` |
| Policy rules (`spec.policy`) | Parsed and ignored | Applied to tool-list items |
| Credentials | `credential: <alias>` in `http` and `agent` steps, read from `NOETL_CREDENTIAL_<ALIAS>` or from files written by `noetl credential set` | `auth: <alias>` fetched from the server's credential store; `keychain:` entries |

## A playbook that runs on both

Keep to the common subset: a first step named `start`, a `tool` map on every step, kinds
both runtimes run with fields both read, and `next` as a router or a list of targets. Do not
pass values between steps.

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: portable_example
  path: examples/portable_example

workload:
  url: "https://httpbin.org/get"

workflow:
  - step: start
    tool:
      kind: http
      method: GET
      url: "{{ workload.url }}"
    next:
      arcs:
        - step: done

  - step: done
    tool:
      kind: noop
```

## See also

- [Local Playbook Execution](/docs/cli/local_execution)
- [DSL reference](/docs/reference/dsl/)
