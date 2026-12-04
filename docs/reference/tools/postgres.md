---
sidebar_position: 2
title: Postgres Tool
description: Fields, connection, result shape and retry for kind postgres, as the worker runs it today
---

# Postgres Tool

`kind: postgres` runs SQL against PostgreSQL. Source: `noetl-tools/src/tools/postgres.rs`
(4.7.1, the version noetl/worker v6.19.2 pins).

## Example

```yaml
- step: active_users
  tool:
    kind: postgres
    auth: pg_app
    query: "SELECT id, email FROM users WHERE active = $1"
    params: [true]
  next:
    arcs:
      - step: end
```

## Fields

| Field | Type | Default | Meaning |
|---|---|---|---|
| `query` (or `command`) | string | required | SQL. |
| `params` | list | `[]` | Positional parameters for `$1`, `$2`, … |
| `auth` | string | none | Credential alias of type `postgres`; fills the connection fields below. |
| `connection_string` | string | none | Full connection string. |
| `host`, `port`, `user`, `password`, `database` | | `port` 5432 | Connection fields. A field set here wins over the credential. |
| `schema` | string | none | Runs `SET search_path TO <schema>` first. |
| `as_objects` | boolean | `true` | Return rows as objects (`true`) or as arrays. |

A `connection:` key is not read by this tool. Use `auth:` or `connection_string:`.

## Parameter types

A rendered template value is typed before it is bound. A value that renders as a whole
number becomes a number, `true`/`false` becomes a boolean, and an empty string or `null`
becomes `NULL` (`render_to_value`, `orchestrate-core/src/template.rs`). Numbers bind as
`bigint` or `double precision`, booleans as `boolean`, and anything else as text
(`json_to_pg_param`). Postgres does not convert a bound value to another type, so cast in
the SQL:

- `$1::bigint` for an `integer` column;
- `$1::text::jsonb` for JSON, passing `"{{ value | tojson }}"`.

## Several statements

When `params` is empty, the tool splits the SQL on `;`. It skips `;` inside `$$ … $$`
blocks. It runs every statement except the last as one batch, then runs the last one
normally. With `params`, the SQL must be one statement.

## Result

- A last statement that starts with `SELECT` or `WITH` returns
  `{columns, rows, row_count}`.
- Any other statement returns `{affected_rows}`. That includes `INSERT … RETURNING`,
  whose rows are not returned.

Read rows in a later step as `{{ active_users.rows }}`, or as `{{ output.rows }}` in this
step's `set:` and `next`.

## Retry

Retry is a policy, so the call has to be in a tool list:

```yaml
- step: store_page
  tool:
    - insert:
        kind: postgres
        auth: pg_app
        command: "INSERT INTO results (id, body) VALUES ($1::bigint, $2)"
        params: ["{{ workload.id }}", "{{ workload.body }}"]
        spec:
          policy:
            rules:
              - when: "{{ output.status == 'error' }}"
                then: { do: retry, attempts: 5, backoff: exponential, delay: 2 }
  next:
    arcs:
      - step: end
```

A policy cannot see the SQLSTATE code: `output.error` is always `{retryable: false}` in
this version, and there is no `outcome.pg.code`.
