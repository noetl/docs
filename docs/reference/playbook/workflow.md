# Workflow (steps and routing) — current DSL

:::caution[Not the current runtime]
This page was written as a design document, partly for the retired Python runtime, and
describes constructs that the current server (noetl/server v3.165.5), worker (v6.19.2) and
tools (v4.7.3) do not implement. What differs:

- Policy rules see `output` (`status`, `data`, `error`) and `_attempt`, not `outcome`; there is no `_prev` (`task_sequence.rs`).
- There is no `step.done` / `step.failed` event to route on. `event.name` is set only for a loop step's arcs, to `loop.done`; other arcs route on `output` (`orchestrate-core/src/orchestrator.rs`). A failed step does not follow its `next` arcs.
- `step.when`, `spec.next_mode` and root `vars` are in the grammar (root `vars` is parsed but unused); the claim that they were removed is wrong.

For what runs today, use the [DSL overview](/docs/reference/dsl/), the
[Generated DSL reference](/docs/reference/dsl/generated/) and
[The NoETL Book](https://book.noetl.dev) Chapters 4 to 7.
:::


In current DSL, `workflow:` is a list of steps connected by **server-side routing** (`step.next` router + `next.arcs[]`).

A step is composed from:
- **Admission (server):** `step.spec.policy.admit.rules`
- **Execution (worker):** `step.tool` (ordered pipeline of labeled tasks)
- **Routing (server):** `step.next.spec` + `step.next.arcs[]` guarded by `when`

Standard removals (vs legacy docs):
- no step `type:` variants (http/python/iterator/…)
- no `step.when`
- no `eval`/`expr`/`case` conditionals (use `when` only)
- no step-level `retry:` wrappers (retry belongs to `task.spec.policy.rules`)
- no special “sink” kind (storage is “just tools” returning references)

## Minimal example

```yaml
workflow:
  - step: start
    next:
      spec: { mode: exclusive }
      arcs:
        - step: fetch

  - step: fetch
    tool:
      - call:
          kind: http
          method: GET
          url: "{{ workload.api_url }}/health"
          spec:
            policy:
              rules:
                - when: "{{ outcome.status == 'error' }}"
                  then: { do: fail }
                - else:
                    then: { do: break }
    next:
      spec: { mode: exclusive }
      arcs:
        - step: end
          when: "{{ event.name == 'step.done' }}"

  - step: end
    tool:
      - done: { kind: noop }
```

## References
- `documentation/docs/reference/dsl/playbook_structure.md`
- `documentation/docs/reference/dsl/step_spec.md`
