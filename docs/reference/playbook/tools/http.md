# HTTP tool (playbook authoring)

This page once described an older HTTP plugin shape (`tool: http`, `endpoint`, `case`,
`sink`). None of those keys exists now.

Use `kind: http` in `step.tool`, with `url`. Retries are policy rules on an item of a tool
list; routing is `step.next.arcs[]`.

## See also
- [HTTP tool reference](/docs/reference/tools/http)
- [Policy rules](/docs/reference/tools/#policy-rules)
- [Pagination patterns](/docs/examples/pagination/pagination-patterns)
