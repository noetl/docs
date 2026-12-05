---
sidebar_position: 10
title: Transfer Tool
description: Fields for kind transfer, which moves rows from a source to a target in one step
---

# Transfer Tool

`kind: transfer` reads rows from a source and writes them to a target in chunks, in one
step. Source: `noetl-tools/src/tools/transfer.rs` (4.7.1).

Server v4.0.0 rejects `kind: snowflake_transfer` and the hint is to use `kind: transfer`.
See [snowflake_transfer (retired)](/docs/reference/playbook/tools/snowflake_transfer_quickstart).

## Example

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
      mapping:
        id: id
        total: total
    chunk_size: 1000
    mode: append
  next:
    arcs:
      - step: end
```

## Fields

| Field | Meaning |
|---|---|
| `source.type` (or `tool`, `kind`) | `snowflake`, `postgres`, `http` or `duckdb`. |
| `source.query` | SQL, for database sources. |
| `source.url`, `source.method`, `source.headers`, `source.data_path` | For `http` sources. `method` defaults to GET; `data_path` picks the list of rows out of the response. |
| `source.auth`, `source.connection` | Credential alias, or connection string. |
| `target.type` (or `tool`, `kind`) | `snowflake`, `postgres` or `duckdb`. |
| `target.table` | Destination table. (`target.query` is accepted but not read.) |
| `target.mapping` | Target column → source field. It belongs under `target`, not at the top level. |
| `target.auth`, `target.connection` | Credential alias, or connection string. |
| `chunk_size` | Rows per chunk. Default 1000. |
| `mode` | `append` (default) or `replace` (clears the target first). `upsert` is accepted but in this version writes like `append`. |

Supported pairs: postgres → postgres, http → postgres, duckdb → postgres, postgres → duckdb,
snowflake → postgres and postgres → snowflake. Any other pair fails the step.

The worker resolves `source.auth` and `target.auth` separately, so each end can use its
own credential type.
