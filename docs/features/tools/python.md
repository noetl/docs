# Python Tool

Run inline Python code inside a playbook step.

## Basic Usage

```yaml
- step: transform
  tool:
    kind: python
    input:
      value: "{{ workload.input }}"
    code: |
      result = {"value": value, "status": "ok"}
  next:
    arcs:
      - step: end
```

## Notes

- Each key of `input` (or `args`) becomes a global variable in the script.
- Set `result`, or define `main(...)` and return a value; either becomes the step result.
- `libs` is not read; packages must already be in the worker image.
- Full field list: [Python tool reference](/docs/reference/tools/python).
