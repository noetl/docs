---
sidebar_position: 4
title: DuckLake Tool
description: kind ducklake runs as DuckDB in the Rust worker
---

# DuckLake Tool

In the Rust worker `kind: ducklake` is an alias of [`kind: duckdb`](/docs/reference/tools/duckdb). It takes the
same fields (`query`/`command`, `params`, `db_path`, `as_objects`) and returns the same
result. Source: `noetl-tools/src/tools/ducklake.rs` (4.7.1).

The fields an older runtime read (`catalog_connection`, `catalog_name`, `data_path`, a
Postgres metastore through `auth`) are not read. To use a DuckLake catalog, attach it with
SQL:

```yaml
- step: lake_query
  tool:
    kind: ducklake
    query: |
      INSTALL ducklake; LOAD ducklake;
      ATTACH 'ducklake:postgres:dbname=lake host=pg' AS lake (DATA_PATH '/data/lake/');
      SELECT count(*) AS n FROM lake.events;
  next:
    arcs:
      - step: end
```

Keep credentials out of the SQL text; the connection string above has none.
