# HTTP Tool

Call HTTP endpoints, with optional auth.

## Basic Usage

```yaml
- step: fetch
  tool:
    kind: http
    method: GET
    url: "https://api.example.com/v1/health"
  next:
    arcs:
      - step: end
```

## Notes

- `headers`, `params`, `json`, `form` and `body` shape the request; `timeout_seconds`
  defaults to 30.
- The result is `{status_code, headers, data, body}`, so a response field is
  `{{ fetch.data.<field> }}` in a later step.
- Retries are policy rules in a tool list; there is no `retry:` field. Pagination uses a
  tool list with `do: jump`; there is no `loop.pagination` block.
- Full field list: [HTTP tool reference](/docs/reference/tools/http).
