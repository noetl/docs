# Step patterns (overview)

A step has no `type:`. What it does depends on its `tool.kind`. A step is built from:

- `tool`: one tool (`kind: ...`) or a tool list, which runs as a `task_sequence` on one
  worker;
- `when`: a guard; the step is skipped when it renders false;
- `loop`: optional fan-out over `in`, with `iterator` naming the item and
  `spec.mode` (`sequential`, `parallel` or `cursor`). `kind: iterator` is retired in
  server v4.0.0; the hint is to use `loop:` on the step
  ([iterator](/docs/reference/tools/iterator));
- `set`: values written after the step (for example `ctx.total: "{{ output.data.n }}"`);
- `next`: the routing (`next.arcs[]` with optional `when`, and `next.spec.mode`).

There is no `spec.policy.admit`, no step-level `retry:`, `sink:` or `case:`. The full key
list is in the [DSL reference](/docs/reference/dsl/).

Tools:

- [HTTP](/docs/reference/tools/http), [Postgres](/docs/reference/tools/postgres),
  [Python](/docs/reference/tools/python), [DuckDB](/docs/reference/tools/duckdb),
  [Snowflake](/docs/reference/tools/snowflake), and the rest in the
  [Tools overview](/docs/reference/tools/).
- Retries: [policy rules](/docs/reference/tools/#policy-rules), which run only in a tool
  list.
