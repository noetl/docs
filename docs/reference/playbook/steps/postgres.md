# Postgres in steps

Use `kind: postgres` in `step.tool`. To retry, put the call in a tool list:

```yaml
- step: write_rows
  tool:
    - insert:
        kind: postgres
        auth: pg_k8s
        command: "INSERT INTO my_table (col) VALUES ('x')"
        spec:
          policy:
            rules:
              - when: "{{ output.status == 'error' }}"
                then: { do: retry, attempts: 5, backoff: exponential, delay: 2 }
  next:
    arcs:
      - step: end
```

A policy cannot branch on the SQLSTATE code: there is no `outcome.pg.code`, and
`output.error` carries only `retryable: false` in this version.

## See also
- [Postgres tool](/docs/reference/tools/postgres)
