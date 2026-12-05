# Loops in steps

:::warning[kind: iterator is retired]
Server v4.0.0 rejects `kind: iterator`. Use `loop:` on the step. See
[iterator (retired)](/docs/reference/tools/iterator).

```yaml
# Before — rejected
- step: per_city
  tool:
    kind: iterator

# After — the loop below
- step: per_city
  loop:
    in: "{{ workload.cities }}"
    iterator: city
```
:::

Iteration is a step modifier, `loop:`, not a step type:

```yaml
- step: per_city
  loop:
    in: "{{ workload.cities }}"
    iterator: city
    spec:
      mode: parallel
  tool:
    kind: http
    method: GET
    url: "{{ workload.base_url }}/weather"
    params:
      lat: "{{ iter.city.lat }}"
      lon: "{{ iter.city.lon }}"
  next:
    arcs:
      - step: summarize
        when: "{{ event.name == 'loop.done' }}"
```

- The current item is `{{ iter.<iterator> }}` (here `iter.city`); `iter._index` and
  `iter._total` are also set.
- `loop.spec.mode` is `sequential` (default), `parallel` or `cursor`.
- Route on `event.name == 'loop.done'` to continue after the last item.

## See also
- [DSL reference](/docs/reference/dsl/)
