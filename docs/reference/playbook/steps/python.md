# Python in steps

Use `kind: python` in `step.tool`:

```yaml
- step: transform
  tool:
    kind: python
    input:
      items: "{{ workload.items }}"
    code: |
      result = {"count": len(items)}
  next:
    arcs:
      - step: end
```

The result is readable in later steps as `{{ transform.count }}`. To retry on an error,
use a one-item tool list with `spec.policy.rules`.

## See also
- [Python tool](/docs/reference/tools/python)
- [Script execution](/docs/reference/script_execution)
