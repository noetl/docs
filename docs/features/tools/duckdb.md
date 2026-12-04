# DuckDB Tool

Run DuckDB SQL on the worker for local analytics or light ETL.

## Basic Usage

```yaml
- step: duckdb_query
  tool:
    kind: duckdb
    query: |
      CREATE TABLE t AS SELECT * FROM range(3) r(n);
      SELECT sum(n) AS total FROM t;
  next:
    arcs:
      - step: end
```

## Notes

- The SQL goes in `query` (or `command`). Several statements are allowed; the last one
  gives the result.
- `db_path` points at a database file. Without it the database is in memory and is gone
  when the step ends.
- Full field list: [DuckDB tool reference](/docs/reference/tools/duckdb).
