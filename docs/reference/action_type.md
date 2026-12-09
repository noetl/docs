# NoETL Tool Tasks Guide 

:::caution[Not the current runtime]
This page was written as a design document, partly for the retired Python runtime, and
describes constructs that the Rust server, worker and tools did not implement when
checked (noetl/server v3.165.5, worker v6.19.2, tools v4.7.3). What differs:

- `set_ctx` / `set_iter` do not exist; a policy rule writes values with `then.set`, and a step with `set:` (`tools/src/tools/task_sequence.rs`, `orchestrate-core/src/state.rs`).
- Policy rules see `output` (`status`, `data`, `error`) and `_attempt`, not `outcome`; there is no `_prev` (`task_sequence.rs`).
- There is no `step.done` / `step.failed` event to route on. `event.name` is set only for a loop step's arcs, to `loop.done`; other arcs route on `output` (`orchestrate-core/src/orchestrator.rs`). A failed step does not follow its `next` arcs.

For what runs today, use the [DSL overview](/docs/reference/dsl/), the
[Generated DSL reference](/docs/reference/dsl/generated/) and
[The NoETL Book](https://book.noetl.dev) Chapters 4 to 7.
:::


This page aligns “task/action” documentation to **current DSL** (see `documentation/docs/reference/dsl/step_spec.md`).

In current DSL:
- A step executes an ordered **pipeline** of tool tasks under `step.tool`.
- Each pipeline item is a tool task with `kind: ...` (http/postgres/python/…).
- All conditionals use `when` (no legacy `eval`/`expr`/`case`).
- Retry/pagination/branching inside a step is expressed via `task.spec.policy.rules`.
- Routing between steps is server-side via `step.next.spec` + `step.next.arcs[]`.

---

## Standard step shape (reminder)

```yaml
- step: some_step
  spec:            # optional (admission/lifecycle)
    policy:
      admit:
        rules:
          - else:
              then: { allow: true }

  loop:            # optional
    in: "{{ workload.items }}"
    iterator: item
    spec: { mode: parallel, max_in_flight: 10 }

  tool:            # ordered pipeline
    - first_task:  { kind: http, ... }
    - second_task: { kind: postgres, ... }

  next:            # router
    spec: { mode: exclusive }
    arcs:
      - step: next_step
        when: "{{ event.name == 'step.done' }}"
```

---

## Example: HTTP → Postgres (pipeline)

```yaml
- step: fetch_and_store
  tool:
    - fetch:
        kind: http
        method: GET
        url: "{{ workload.api_url }}/items"
        spec:
          policy:
            rules:
              - when: "{{ outcome.status == 'error' and outcome.http.status in [429,500,502,503,504] }}"
                then: { do: retry, attempts: 5, backoff: exponential, delay: 2 }
              - when: "{{ outcome.status == 'error' }}"
                then: { do: fail }
              - else:
                  then: { do: continue }

    - store:
        kind: postgres
        auth: pg_k8s
        command: "INSERT INTO items(raw) VALUES ('...')"
        spec:
          policy:
            rules:
              - when: "{{ outcome.status == 'error' }}"
                then: { do: fail }
              - else:
                  then: { do: break }
```

---

## Tool kinds

See:
- `documentation/docs/reference/tools/index.md`
- `documentation/docs/reference/tools/http.md`
- `documentation/docs/reference/tools/postgres.md`
- `documentation/docs/reference/tools/python.md`
- `documentation/docs/reference/tools/duckdb.md`
- `documentation/docs/reference/tools/snowflake.md`
- `documentation/docs/reference/tools/container.md`
- `documentation/docs/reference/tools/gcs.md`
- `documentation/docs/reference/tools/nats.md`
- `documentation/docs/reference/tools/transfer.md`
- `documentation/docs/reference/tools/ducklake.md`
- `documentation/docs/reference/tools/artifact_tool.md`

---

## Legacy → Standard mapping

| Legacy docs | current DSL |
|---|---|
| `call:` / `type:` | tool task `kind:` |
| `endpoint:` (HTTP) | `url:` |
| `next: [ ... ]` list | `next.spec` + `next.arcs[]` |
| step-level `retry:` | `task.spec.policy.rules` |
| root/step `vars:` | `ctx` / `iter` via `set_ctx` / `set_iter` |
