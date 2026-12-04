# Snowflake ↔ Postgres transfer (implementation notes)

`kind: snowflake_transfer` is accepted by the server but no worker runs it (`Tool not
found: snowflake_transfer`). Use `kind: transfer` with `source.type: snowflake` and
`target.type: postgres`, or the reverse.

## See also
- [Transfer tool](/docs/reference/tools/transfer)
- [Snowflake tool](/docs/reference/tools/snowflake)
- [Postgres tool](/docs/reference/tools/postgres)
