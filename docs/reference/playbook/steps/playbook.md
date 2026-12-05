# Playbook composition in steps

:::warning[kind: playbooks is retired]
Server v4.0.0 rejects `kind: playbooks` (plural). Use `kind: playbook`. See
[playbooks (retired)](/docs/reference/tools/playbooks).

```yaml
# Before — rejected
- step: run_child
  tool:
    kind: playbooks
    path: catalog/path/to/child

# After
- step: run_child
  tool:
    kind: playbook
    path: catalog/path/to/child
```
:::

`kind: playbook` starts another playbook from the catalog. Source:
`noetl-tools/src/tools/playbook.rs` (4.7.1).

```yaml
- step: run_child
  tool:
    kind: playbook
    path: catalog/path/to/child
    input:
      user_id: "{{ workload.user_id }}"
    return_result: true
    result_step: finish
  next:
    arcs:
      - step: end
```

| Field | Meaning |
|---|---|
| `path` or `catalog_id` | Which playbook to run. `version` picks a version. |
| `input` / `args` / `payload` | The child's workload. |
| (none of the next three) | The step returns at once with the child's `execution_id`. |
| `return_step: <name>` | Wait for the child and return its status payload. |
| `return_result: true` | Wait for the child and return its result; `result_step` names the child step whose result to use. |
| `timeout`, `poll_interval` | Seconds, for the waiting forms. |

## See also
- [Tools overview](/docs/reference/tools/)
