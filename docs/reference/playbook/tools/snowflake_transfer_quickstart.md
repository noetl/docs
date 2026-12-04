# Snowflake ↔ Postgres transfer (quickstart)

```yaml
- step: copy_orders
  tool:
    kind: transfer
    source:
      type: snowflake
      auth: sf_prod
      query: "SELECT id, total FROM orders"
    target:
      type: postgres
      auth: pg_app
      table: orders_copy
    mode: append
  next:
    arcs:
      - step: end
```

- `kind: snowflake_transfer` is accepted by the server but no worker runs it; use
  `kind: transfer`.
- `source.auth` and `target.auth` are resolved separately.
- To retry, put the call in a tool list with `spec.policy.rules`.

## See also
- [Transfer tool](/docs/reference/tools/transfer)
