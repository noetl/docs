---
title: Snowflake transfer (retired)
sidebar_label: snowflake_transfer (retired)
description: kind snowflake_transfer is retired. Server v4.0.0 rejects it; use kind transfer.
---

# Snowflake ↔ Postgres transfer (quickstart)

:::warning[Retired in server v4.0.0]
Server v4.0.0 rejects `kind: snowflake_transfer`. Registration and `/api/dsl/validate`
fail with the message below. There is no override. Source: `ToolKind::retirement()` in
[orchestrate-core/src/playbook.rs](https://github.com/noetl/server/blob/v4.0.0/orchestrate-core/src/playbook.rs)
([v4.0.0](https://github.com/noetl/server/releases/tag/v4.0.0)).

```text
step '<name>' uses tool kind 'snowflake_transfer', which no worker executes (retired); use `kind: transfer`.
```
:::

```yaml
# Before — rejected by server v4.0.0
- step: copy_orders
  tool:
    kind: snowflake_transfer
    source:
      type: snowflake
      auth: sf_prod
      query: "SELECT id, total FROM orders"
    target:
      type: postgres
      auth: pg_app
      table: orders_copy

# After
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

- `source.auth` and `target.auth` are resolved separately.
- To retry, put the call in a tool list with `spec.policy.rules`.

## See also

- [Transfer tool](/docs/reference/tools/transfer)
