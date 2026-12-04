# Postgres Tool

Run SQL statements against PostgreSQL.

## Basic Usage

```yaml
- step: query
  tool:
    kind: postgres
    auth: pg_local
    query: "SELECT 1 AS ok"
  next:
    arcs:
      - step: end
```

## Notes

- `auth` names a credential of type `postgres`; the worker fills in host, port, user,
  password and database from it. `connection_string` also works.
- Put the SQL in `query` (or `command`). Several statements are allowed when there are no
  `params`. There is no `script` field.
- Full field list: [Postgres tool reference](/docs/reference/tools/postgres).
