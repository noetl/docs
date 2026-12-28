---
sidebar_position: 0
title: Tools Overview
description: Which tool kinds server v4.0.0 admits, which are flag-gated or retired, and how a step calls them
---

# NoETL Tools Reference

A step does its work through `tool:`. The tool's `kind` picks the executor.

- **Admission** is from **noetl/server v4.0.0**: `ToolKind::retirement()` and
  `ToolKindGates` in
  [orchestrate-core/src/playbook.rs](https://github.com/noetl/server/blob/v4.0.0/orchestrate-core/src/playbook.rs)
  ([v4.0.0 release](https://github.com/noetl/server/releases/tag/v4.0.0)).
- **Executors** below are from **noetl-tools 4.7.1**, which **noetl/worker v6.19.2** pins.
  noetl-tools 4.7.3 has the same tool config fields.
- **Later executor changes** documented on their pages: from noetl-tools 6.3.0 the
  `shell`, `python` and `agent` (claude-code) children inherit a filtered worker
  environment ([Subprocess environment](/docs/reference/tools/subprocess_environment));
  from noetl-tools 6.4.1 `http` redacts credential-bearing response headers
  ([HTTP: Response headers](/docs/reference/tools/http#response-headers)). noetl/worker
  v7.0.7 pins noetl-tools 6.4.0, so it has the first change but not the second.

## Admitted by default

These kinds are in `enabled_tool_kinds` with the default gates (every gate closed).

| Kind | Worker runs it | Page |
|---|---|---|
| `http` | yes | [HTTP](/docs/reference/tools/http) |
| `postgres` | yes | [Postgres](/docs/reference/tools/postgres) |
| `python` | yes | [Python](/docs/reference/tools/python) |
| `duckdb` | yes (image built with DuckDB) | [DuckDB](/docs/reference/tools/duckdb) |
| `ducklake` | yes, as an alias of `duckdb` | [DuckLake](/docs/reference/tools/ducklake) |
| `snowflake` | yes | [Snowflake](/docs/reference/tools/snowflake) |
| `transfer` | yes | [Transfer](/docs/reference/tools/transfer) |
| `container` | yes (Kubernetes Job plus callback) | [Container](/docs/reference/tools/container) |
| `nats` | yes | [NATS](/docs/reference/tools/nats) |
| `artifact` | yes, `action: get` only | [Artifact](/docs/reference/tools/artifact_tool) |
| `subscription` | yes | [Subscription](/docs/reference/tools/subscription) (Pub/Sub `publish` and `extend` need noetl-tools 6.4.0) |
| `rhai`, `shell`, `noop`, `script`, `playbook`, `task_sequence` | yes | see below |
| `wasm` | yes, on a worker built with the `wasm-plugin` feature (the default) | The noetl CLI also runs it locally: [Local `kind: wasm`](/docs/cli/wasm) |
| `workbook` | resolved by the server before dispatch | [Workbook](/docs/reference/playbook/workbook) |

The worker registry is `create_default_registry()` in `noetl-tools/src/tools/mod.rs`, plus
`mcp` and the optional `agent` in `worker/src/executor/command.rs`. The worker also
registers `provider` and `result_fetch`, but the server does not accept those kinds, so a
playbook cannot reach them.

## Flag-gated kinds

`mcp` and `agent` are not retired. Both default to **off**. From server v4.10.0, a
kind is enabled when its variable is `1`, `true`, `yes` or `on` (trimmed, any case);
the gate fails closed, so any other value, including unset, leaves the kind refused
([server#639](https://github.com/noetl/server/pull/639)). Before v4.10.0, `ToolKindGates::from_lookup` enabled a kind only when its
variable was the exact string `true`. Changing a flag needs a restart.

| Kind | Server flag | Default | What else is required | Page |
|---|---|---|---|---|
| `mcp` | `NOETL_TOOL_KIND_MCP` | off | Any noetl/worker runs it once the server admits it. No worker flag. | [MCP](/docs/reference/tools/mcp) |
| `agent` | `NOETL_TOOL_KIND_AGENT` | off | Worker must also start with `NOETL_WORKER_AGENT_TOOL=true` (default off). The shared pool refuses `framework: claude-code`. A playbook-bound `tools:` entry also needs `NOETL_WORKER_AGENT_PLAYBOOK_TOOLS=true` on the worker. | [Agent](/docs/reference/tools/agent) |

When the server flag is off, registration and `/api/dsl/validate` fail with:

```text
step '<name>' uses tool kind '<kind>', which is recognised but disabled on this server; <FLAG>=true enables it
```

## Local-only kinds

The local CLI runtime (`noetl/cli` `v9.28.0`, `noetl-tools` `6.7.0`) supports four
CLI-only tool kinds that `noetl/server` does not admit (the worker registers
`provider`, but it is unreachable through server admission; `object_store`, `auth`, and
`sink` are not registered on the worker):

| Kind | Local CLI (`-r local`) | Server / Worker | Page |
|---|---|---|---|
| `object_store` | yes (GCS and S3-compatible stores) | rejected by server; not registered on worker | [object_store (local CLI)](/docs/reference/tools/object_store) |
| `provider` | yes | rejected by server (registered on worker, unreachable) | — |
| `auth` | yes | rejected by server; not registered on worker | — |
| `sink` | yes | rejected by server; not registered on worker | — |

Key CLI behaviors for local-only kinds:

- **Run locally:** execute playbooks with `noetl run playbook.yaml -r local`.
- **Validate locally:** run `noetl dsl validate playbook.yaml --runtime local --strict`
  to validate literal `object_store` tool keys, `auth:` fields, and
  provider/operation compatibility (those checks fail even without `--strict`, while
  `--strict` also refuses dialect warnings; templated values are checked at run time).
  `noetl dsl validate --runtime distributed` reports local-only kinds as errors.
- **Local emulators:** set `STORAGE_EMULATOR_HOST` (for example
  `STORAGE_EMULATOR_HOST=127.0.0.1:4443` with `fake-gcs-server -scheme http`) to run
  GCS `object_store` steps anonymously without looking up alias credentials (templated
  `{{ keychain.* }}` references must still resolve), or point S3 steps at a local
  `http://` endpoint such as MinIO or RustFS (set `NO_PROXY=127.0.0.1,localhost` if
  `HTTP_PROXY` is configured).
- **Templated per-tenant `auth:` (`keychain_refs`):** `noetl/cli` `v9.28.0` scans
  local-only steps into a `keychain_refs` side table so `{{ keychain.<alias>.* }}`
  templates inside `auth:` or other fields resolve before step execution, in both
  single tools and tool lists.

## Retired in server v4.0.0

Server v4.0.0 rejects these kinds at registration, `/api/dsl/validate`, and
`/api/dsl/tools`. There is no override. Each kind stays in the enum, so a stored command
that names it still decodes, but a playbook that uses it is not admitted. The hints below
are the exact strings from `ToolKind::retirement()`.

| Kind | Replacement | Page |
|---|---|---|
| `iterator` | use `loop:` on the step | [iterator](/docs/reference/tools/iterator) |
| `playbooks` | use `kind: playbook` | [playbooks](/docs/reference/tools/playbooks) |
| `secrets` | use a `keychain:` entry | [secrets](/docs/reference/tools/secrets) |
| `snowflake_transfer` | use `kind: transfer` | [snowflake_transfer](/docs/reference/playbook/tools/snowflake_transfer_quickstart) |
| `gateway` | use `kind: http` | [gateway](/docs/reference/tools/gateway) |
| `gcs` | no worker implements it; no direct replacement | [gcs](/docs/reference/tools/gcs) (local CLI: [object_store](/docs/reference/tools/object_store)) |

The admission error is:

```text
step '<name>' uses tool kind '<kind>', which no worker executes (retired); <hint>.
```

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
