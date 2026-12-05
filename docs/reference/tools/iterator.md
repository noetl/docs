---
sidebar_position: 20
sidebar_label: iterator (retired)
title: Iterator tool (retired)
description: kind iterator is retired. Server v4.0.0 rejects it; use loop on the step.
---

# Iterator tool (retired)

:::warning[Retired in server v4.0.0]
Server v4.0.0 rejects `kind: iterator`. Registration and `/api/dsl/validate` fail with
the message below. There is no override. The kind still decodes if a stored command
names it, but a playbook that uses it is not admitted. Source: `ToolKind::retirement()`
in [orchestrate-core/src/playbook.rs](https://github.com/noetl/server/blob/v4.0.0/orchestrate-core/src/playbook.rs)
([v4.0.0](https://github.com/noetl/server/releases/tag/v4.0.0)).

```text
step '<name>' uses tool kind 'iterator', which no worker executes (retired); use `loop:` on the step.
```
:::

The replacement is `loop:` on the step. `iterator` inside `loop:` is the name bound as
`iter.<name>`. It is not a tool kind.

```yaml
# Before — rejected by server v4.0.0
- step: each_id
  tool:
    kind: iterator
    in: "{{ workload.ids }}"
    iterator: id

# After
- step: each_id
  loop:
    in: "{{ workload.ids }}"
    iterator: id
  tool:
    kind: http
    method: GET
    url: "{{ workload.api_url }}/items/{{ iter.id }}"
```

## See also

- [Loops in steps](/docs/reference/playbook/steps/iterator)
- [DSL: Loops](/docs/reference/dsl/#loops)
- [Tools overview](/docs/reference/tools/)
