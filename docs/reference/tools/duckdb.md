---
sidebar_position: 3
title: DuckDB Tool
description: Fields and result shape for kind duckdb, as the worker runs it today
---

# DuckDB Tool

`kind: duckdb` runs SQL in DuckDB on the worker. Source: `noetl-tools/src/tools/duckdb.rs`
(4.7.1). The shipped worker image is built with DuckDB (`duckdb-integration` feature); a
worker built without it has a stub that fails the step.

## Example

```yaml
- step: summarize
  tool:
    kind: duckdb
    query: |
      CREATE TABLE t AS SELECT * FROM range(10) r(n);
      SELECT count(*) AS n FROM t;
  next:
    arcs:
      - step: end
```

## Fields

| Field | Type | Default | Meaning |
|---|---|---|---|
| `query` (or `command`) | string | required | SQL. Several statements are allowed. |
| `params` | list | `[]` | Positional parameters. |
| `db_path` | string | in-memory | Database file. |
| `as_objects` | boolean | `true` | Rows as objects or as arrays. |

`commands`, `queries`, `cmds`, `*_b64`, `database`, `script` and `auth` are not read.
Attach or load extensions with SQL in `query` (for example `INSTALL httpfs; LOAD httpfs;`).

## Result

A last statement that returns rows gives `{columns, rows, row_count}`. Any other statement
gives `{affected_rows}`.

Retry works as for other tools: put the call in a tool list with `spec.policy.rules`.
See the [Tools overview](/docs/reference/tools/#policy-rules).
