---
sidebar_position: 0
title: Tools Overview
description: Which tool kinds the server accepts, which ones a worker can run, and how a step calls them
---

# NoETL Tools Reference

A step does its work through `tool:`. The tool's `kind` picks the executor. This page
describes the runtime as it is in the code today:

- the server's parser, from **noetl/server v3.165.5**;
- the executors, from **noetl-tools 4.7.1**, which **noetl/worker v6.19.2** pins exactly.
  noetl-tools 4.7.3 has the same tool config fields.

## Accepted kinds and executable kinds

The server and the worker keep separate lists. The server accepts a playbook whose
`kind` is in its list, and the worker then needs a registered tool of that name.

| Kind | Server accepts | Worker runs it | Page |
|---|---|---|---|
| `http` | yes | yes | [HTTP](/docs/reference/tools/http) |
| `postgres` | yes | yes | [Postgres](/docs/reference/tools/postgres) |
| `python` | yes | yes | [Python](/docs/reference/tools/python) |
| `duckdb` | yes | yes (image built with DuckDB) | [DuckDB](/docs/reference/tools/duckdb) |
| `ducklake` | yes | yes, as an alias of `duckdb` | [DuckLake](/docs/reference/tools/ducklake) |
| `snowflake` | yes | yes | [Snowflake](/docs/reference/tools/snowflake) |
| `transfer` | yes | yes | [Transfer](/docs/reference/tools/transfer) |
| `container` | yes | yes (Kubernetes Job plus callback) | [Container](/docs/reference/tools/container) |
| `nats` | yes | yes | [NATS](/docs/reference/tools/nats) |
| `artifact` | yes | yes, `action: get` only | [Artifact](/docs/reference/tools/artifact_tool) |
| `rhai`, `shell`, `noop`, `script`, `playbook`, `task_sequence`, `subscription` | yes | yes | see below |
| `wasm` | yes | yes, on a worker built with the `wasm-plugin` feature (the default) | |
| `workbook` | yes | resolved by the server before dispatch | [Workbook](/docs/reference/playbook/workbook) |
| `mcp` | only with `NOETL_TOOL_KIND_MCP=true` | yes | [MCP](/docs/reference/tools/mcp) |
| `agent` | only with `NOETL_TOOL_KIND_AGENT=true` | only with `NOETL_WORKER_AGENT_TOOL=true` | |
| `gcs`, `gateway`, `iterator`, `secrets`, `snowflake_transfer`, `playbooks` | yes | **no** | [GCS](/docs/reference/tools/gcs) |

The last row matters: a playbook that uses one of those kinds registers and starts, and the
step then fails on the worker with `Tool not found: <kind>`. The worker registry is
`create_default_registry()` in `noetl-tools/src/tools/mod.rs`, plus `mcp` and the optional
`agent` in `worker/src/executor/command.rs`. The server list is `enabled_tool_kinds` in
`orchestrate-core/schema/dsl-manifest.json`.

The worker also registers `provider` and `result_fetch`, but the server does not accept
those kinds, so a playbook cannot reach them.

## One tool or a tool list

```yaml
# One tool: the step runs this tool once.
- step: fetch
  tool:
    kind: http
    method: GET
    url: "{{ workload.api_url }}/items"
  next:
    arcs:
      - step: end

# A tool list: the server sends a task_sequence to one worker,
# which runs the items in order and applies each item's policy.
- step: fetch_with_retry
  tool:
    - get:
        kind: http
        method: GET
        url: "{{ workload.api_url }}/items"
        spec:
          policy:
            rules:
              - when: "{{ output.status == 'error' }}"
                then: { do: retry, attempts: 3, backoff: exponential, delay: 1 }
  next:
    arcs:
      - step: end
```

An item in a tool list may be written as `- label: { kind: ... }` or as
`- name: label` followed by `kind: ...` on the same item. Both decode to the same thing.

:::warning[Policies only run in a tool list]
`spec.policy.rules` is read by the worker's `task_sequence` tool and nowhere else. On a
single tool (`tool: { kind: http, spec: { policy: ... } }`) the rules are ignored. To retry
one call, write it as a one-item list.
:::

## Policy rules

A rule is `when:` plus `then:`, or `else:` with a nested `then:`. Rules are checked in order
and the first match wins. When no rule matches, an error fails the item and a success moves
on to the next item.

| `then.do` | Effect |
|---|---|
| `continue` | Go to the next item. Also used when `do` is missing or unknown. |
| `retry` | Run the same item again. `attempts` defaults to 3, `backoff` to `none`, `delay` to 1. |
| `jump` | Go to the item whose label is `to`. |
| `break` | Stop the list and report success. |
| `fail` | Stop the list and report failure. |

The wait between retries is `0` for `backoff: none` (the default, so the default retry does
not wait), `delay × attempt` for `linear`, `delay × 2^(attempt-1)` for `exponential` and
`delay` for any other value, such as `fixed`.

A rule can read:

- `output.status`: `"success"` or `"error"`;
- `output.data`: the item's result (for `http`, `output.data.status_code` and
  `output.data.data.<field>`);
- `output.error`: always `{retryable: false}` in this version;
- `_attempt`: the attempt number, starting at 1;
- the step's context, and earlier items by label.

`then.set` writes values that later items, and the server, can read (for example
`ctx.total: "{{ output.data.count }}"`).

There is no `outcome`, `_prev`, `set_ctx` or `set_iter`; pages that use them describe an
older design. Source: `noetl-tools/src/tools/task_sequence.rs`.

## Reading a result in a later step

The result of step `fetch` is `{{ fetch.<field> }}` in later steps (`steps.fetch` also
works). For a single `http` tool the result is `{status_code, headers, data, body}`, so a
response field is `{{ fetch.data.<field> }}`. In `next.arcs[].when` and `set:` on the
same step, the result is `output`, as in `{{ output.data.state }}`.

## Credentials

Set `auth: <alias>` on a tool. The worker fetches the credential from the server
(`GET /api/credentials/<alias>`) and fills in the tool's fields according to the
credential's type:

| Credential type | What the worker does |
|---|---|
| `postgres` | sets `host`, `port`, `user`, `password`, `database` (from `db_*` or plain keys) |
| `snowflake` | sets `account`, `user`, `password` or key fields, `warehouse`, `database`, `schema`, `role` |
| `bearer`, `bearer_token`, `api_key`, `basic` | sets an `auth` block of that type for `http` |
| `nats`, `pubsub`, `kafka` | sets the connection fields for `nats` and `subscription` |

Any other type fails the step. A field you set on the tool wins over the credential's
value. In a tool list each item resolves its own `auth`; in `transfer`, `source.auth` and
`target.auth` are resolved separately. Source: `worker/src/executor/auth_alias.rs`.

`{{ secrets.* }}` is not a template variable. Use `auth:`, or `keychain.<name>` for a
keychain entry declared in the playbook.

## See also

- [DSL reference](/docs/reference/dsl/)
- [Auth and keychain](/docs/reference/auth_and_keychain_reference)
