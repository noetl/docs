# HTTP in steps

Use `kind: http` in `step.tool`. To retry, put the call in a tool list and add a policy:

```yaml
- step: call_api
  tool:
    - call:
        kind: http
        method: GET
        url: "{{ workload.api_url }}/v1/data"
        spec:
          policy:
            rules:
              - when: "{{ output.status == 'error' and output.data.status_code in [429, 500, 502, 503, 504] }}"
                then: { do: retry, attempts: 5, backoff: exponential, delay: 2 }
              - when: "{{ output.status == 'error' }}"
                then: { do: fail }
              - else:
                  then: { do: break }
  next:
    arcs:
      - step: end
```

Inside a policy, `output.data` is the tool's whole result, so the HTTP status is
`output.data.status_code` and a body field is `output.data.data.<field>`. There is no
`outcome` variable.

## See also
- [HTTP tool](/docs/reference/tools/http)
- [Policy rules](/docs/reference/tools/#policy-rules)
- [Pagination patterns](/docs/examples/pagination/pagination-patterns)
