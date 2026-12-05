---
sidebar_position: 21
sidebar_label: playbooks (retired)
title: Playbooks tool (retired)
description: kind playbooks is retired. Server v4.0.0 rejects it; use kind playbook.
---

# Playbooks tool (retired)

:::warning[Retired in server v4.0.0]
Server v4.0.0 rejects `kind: playbooks`. Registration and `/api/dsl/validate` fail with
the message below. There is no override. Source: `ToolKind::retirement()` in
[orchestrate-core/src/playbook.rs](https://github.com/noetl/server/blob/v4.0.0/orchestrate-core/src/playbook.rs)
([v4.0.0](https://github.com/noetl/server/releases/tag/v4.0.0)).

```text
step '<name>' uses tool kind 'playbooks', which no worker executes (retired); use `kind: playbook`.
```
:::

The replacement is `kind: playbook` (singular).

```yaml
# Before — rejected by server v4.0.0
- step: run_child
  tool:
    kind: playbooks
    path: catalog/path/to/child

# After
- step: run_child
  tool:
    kind: playbook
    path: catalog/path/to/child
    input:
      user_id: "{{ workload.user_id }}"
```

## See also

- [Playbook composition in steps](/docs/reference/playbook/steps/playbook)
- [Tools overview](/docs/reference/tools/)
