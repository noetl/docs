---
title: Snowflake transfer notes (retired)
sidebar_label: snowflake_transfer notes (retired)
description: kind snowflake_transfer is retired. Server v4.0.0 rejects it; use kind transfer.
---

# Snowflake ↔ Postgres transfer (implementation notes)

:::warning[Retired in server v4.0.0]
Server v4.0.0 rejects `kind: snowflake_transfer`. Registration and `/api/dsl/validate`
fail with the message below. There is no override, and no worker runs the kind.
Source: `ToolKind::retirement()` in
[orchestrate-core/src/playbook.rs](https://github.com/noetl/server/blob/v4.0.0/orchestrate-core/src/playbook.rs)
([v4.0.0](https://github.com/noetl/server/releases/tag/v4.0.0)).

```text
step '<name>' uses tool kind 'snowflake_transfer', which no worker executes (retired); use `kind: transfer`.
```
:::

Use `kind: transfer` with `source.type: snowflake` and `target.type: postgres`, or the reverse.

```yaml
# Before — rejected by server v4.0.0
- step: copy_orders
  tool:
    kind: snowflake_transfer

# After
- step: copy_orders
  tool:
    kind: transfer
    source:
      type: snowflake
    target:
      type: postgres
```

## See also

- [Snowflake transfer quickstart](/docs/reference/playbook/tools/snowflake_transfer_quickstart)
- [Transfer tool](/docs/reference/tools/transfer)
- [Snowflake tool](/docs/reference/tools/snowflake)
- [Postgres tool](/docs/reference/tools/postgres)
