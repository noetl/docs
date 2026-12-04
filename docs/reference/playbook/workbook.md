# Workbook (reusable tools)

`workbook:` is optional. It is a list of named tool definitions that steps can reuse.
Source: `resolve_workbook_references` in `server/src/playbook/parser.rs` (v3.165.5).

```yaml
workbook:
  - name: compute_flag
    tool:
      kind: python
      input:
        temperature_c: null
      code: |
        result = {"is_hot": float(temperature_c) >= 25.0}

workflow:
  - step: start
    tool:
      kind: workbook
      name: compute_flag
      input:
        temperature_c: "{{ workload.temperature_c }}"
    next:
      arcs:
        - step: end
  - step: end
    tool: { kind: noop }
```

- Each entry has `name` and `tool`. A `sink` key is accepted and not read.
- A step uses an entry with `tool: { kind: workbook, name: <entry> }`. When the execution
  starts, the server replaces that tool with the entry's tool.
- The step's `input` is merged over the entry's `input`, key by key; the step's value
  wins.
- A missing `name`, or a name with no entry, fails the execution with a validation error.
- Only a single `tool:` can reference the workbook; an item inside a tool list cannot.
- The older map shape (`workbook: { tasks: { ... } }`) does not parse: `workbook` must be a
  list.

## See also
- [DSL reference](/docs/reference/dsl/)
