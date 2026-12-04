---
sidebar_position: 3
title: Playbook Structure
description: The sections of a NoETL playbook (noetl.io/v2) and what the server and the local runtime do with each.
---

# Playbook Structure

This page walks through each section of a playbook as the code implements it. It was
checked against noetl/server v3.165.5, noetl/worker v6.19.2, noetl/tools v4.7.3 and
noetl/cli v6.4.5. The exact field list is in the [Generated DSL reference](./generated/grammar);
the constructs are explained at length in
[The NoETL Book, Chapter 4](https://book.noetl.dev/ch04-00-anatomy-of-a-playbook.html).

## A complete example

```yaml
apiVersion: noetl.io/v2
kind: Playbook

metadata:
  name: fetch_and_store
  path: examples/fetch_and_store
  description: Fetch a page of records, keep the count, and store them

workload:
  api_url: https://api.example.com
  page_size: 50

keychain:
  - name: example_api
    provider: gcp
    map:
      api_key: projects/my-project/secrets/example-api-key/versions/latest

workbook:
  - name: save_records
    tool:
      kind: postgres
      auth: pg_main
      query: "INSERT INTO fetch_log (fetched) VALUES ({{ fetched }})"

workflow:
  - step: start
    tool:
      - name: fetch
        kind: http
        method: GET
        url: "{{ workload.api_url }}/records?limit={{ workload.page_size }}"
        headers:
          Authorization: "Bearer {{ keychain.example_api.api_key }}"
        spec:
          policy:
            rules:
              - when: "{{ output.status == 'error' and _attempt < 3 }}"
                then: { do: retry, delay: 2, backoff: exponential }
              - when: "{{ output.status == 'error' }}"
                then: { do: fail }
    set:
      ctx.fetched: "{{ output.fetch.data | length }}"
    next:
      spec: { mode: exclusive }
      arcs:
        - step: store
          when: "{{ fetched | int > 0 }}"
        - step: nothing_to_do

  - step: store
    tool:
      kind: workbook
      name: save_records

  - step: nothing_to_do
    tool:
      kind: noop
```

This is a server playbook. The local runtime cannot run it as written, because it does
not read tool lists or `kind: workbook` (see [the table at the end](#server-and-local-runtime)).

## `apiVersion`, `kind`, `metadata`

- `apiVersion` must be exactly `noetl.io/v2` and `kind` exactly `Playbook`; the server
  refuses anything else (`validate_playbook`, `src/playbook/parser.rs`).
- `metadata.name` is required. `path` is the catalog path the playbook registers under.
  `description` and `labels` (a string map) are optional.
- Other `metadata` keys are kept. Some have meaning: `expose.mcp` and `expose.agent` publish
  the playbook as an MCP tool or an A2A agent, and `catalog.hot_reload` lists sub-playbooks
  that may resolve `@latest` inside a pinned execution. Each is behind a server flag; the
  [generated reference](./generated/) lists them.

## `workload`

A map of inputs with defaults. The execute request's payload overrides them. Templates
read them as `{{ workload.<key> }}` or, on the server, as plain `{{ <key> }}`.

## `keychain`

A list that says how credential aliases are **sourced** when they are not simply
credentials registered with the server. Each entry has a `name` and fields such as
`provider` (`gcp`, `aws`, `azure`, `vault`, `k8s`), `map` (output key to secret path),
`auth`, and residency controls (`region`, `residency`, `allowed_regions`,
`no_broker_fallback`).

Steps use a credential in two ways:

- `auth: <alias>` (or `credential: <alias>`) on the tool. The worker fetches the
  credential and merges it into the tool's configuration by credential type.
- `{{ keychain.<alias>.<field> }}` in a template. The server leaves `keychain.*`
  templates unrendered and the worker renders them, so the secret never enters the
  command or the event log.

An unresolved `keychain.*` template renders as an empty string unless the worker runs
with `NOETL_KEYCHAIN_STRICT=true`. The server refuses to register a playbook that
contains obvious secret material (PEM keys, service-account JSON, JWTs, provider tokens).

## `workbook`

A **list** of named reusable tools: each entry is `{name, tool, sink?}`, and `tool` is a
single tool, not a list. A step uses one with `tool: {kind: workbook, name: <entry>}`. The
server replaces the step's tool with the entry's tool when it parses the playbook and
merges the step's `args` over the entry's `args` (`resolve_workbook_references`,
`src/playbook/parser.rs`). An unknown name is an error that lists the names that exist.

## `workflow`

A list of steps. Each step has a unique `step` name and a `tool`; one step must be named
`start`. The keys of a step, the four forms of `next`, conditions, `set:`, `loop:` and
ordered tool lists are described on the [DSL overview](./). In short:

- **Routing** is `next`: a name, a list of names, a list of `{step, when?, args?}`
  targets, or a router `{spec: {mode}, arcs: [{step, when?, set?}]}`. Exclusive by default.
- **Guards** are `when` on an arc (evaluated after the step completes, with `output`) or
  on a step (evaluated before dispatch; a false guard skips the step and follows its
  `next`).
- **State** passes between steps with `set:`. Step and root `vars:` are not read by the
  server.
- **Retry** works through `spec.policy.rules` on an item of a tool list. `spec.on_error`,
  `spec.timeout` and `tool.eval` are parsed and not applied.

## Root keys that do not exist

These appear in older pages and examples. The server does not have them:

| Written as | What happens | Use instead |
|---|---|---|
| `executor:` at the root | ignored by the server (the local CLI reads it) | nothing; pools are chosen by deployment |
| `case:` on a step | refused when an execution starts (`parse_playbook`; registration does not run it) and by `POST /api/dsl/validate` | `step.when` and `next` arcs with `when` |
| a step with no `tool` | refused at execution start and by `/api/dsl/validate` (`tool` is required) | `tool: {kind: noop}` |
| `step.spec.policy.admit` | ignored | `step.when` |
| `set_ctx`, `set_iter` in a policy rule | ignored | `then.set` in the rule, or step `set:` |
| `outcome.*`, `_prev`, `event.name == 'step.done'` | undefined; they render as an empty string | `output.*`, the earlier task's label, a guard on `output` |
| `loop: {mode: parallel}` | `mode` ignored; the loop runs sequentially | `loop: {spec: {mode: parallel}}` |
| `apiVersion: noetl.io/v1` | refused | `noetl.io/v2` |

## Server and local runtime

The local runtime (`noetl run`, noetl/cli) parses the same documents with its own types,
and they differ. From the book's CI-checked examples at CLI v6.4.x:

| Feature | Server | Local |
|---|---|---|
| First step | the step named `start` | the first step in the list (or `--target`) |
| `tool` on every step | required | optional |
| `case:` | refused | still runs |
| `next: b`, `next: [a, b]` | followed | ignored; the run stops after the step |
| Templates | minijinja; undefined renders empty | token substitution; four filters; unknown names left in place |
| `set:` / step `vars:` | `set:` works, `vars:` ignored | `vars:` works, `set:` ignored |
| `loop:` | sequential, parallel, cursor | ignored; the step runs once |
| Tool lists, `kind: workbook` | supported | refused |

Write playbooks for the server's rules (a `start` step, a `tool` on every step, targets or
routers in `next`, no `case:`) and both runtimes accept their structure.
