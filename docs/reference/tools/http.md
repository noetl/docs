---
sidebar_position: 1
title: HTTP Tool
description: Fields, result shape, auth and retry for kind http, as the worker runs it today
---

# HTTP Tool

`kind: http` sends one HTTP request. Source: `noetl-tools/src/tools/http.rs` (4.7.1, the
version noetl/worker v6.19.2 pins).

Server v4.0.0 rejects `kind: gateway` and the hint is to use `kind: http`. See
[gateway (retired)](/docs/reference/tools/gateway).

## Example

```yaml
- step: fetch_user
  tool:
    kind: http
    method: GET
    url: "{{ workload.api_url }}/users/{{ workload.user_id }}"
    headers:
      Accept: application/json
    params:
      expand: profile
    timeout_seconds: 15
  set:
    ctx.email: "{{ output.data.email }}"
  next:
    arcs:
      - step: end
```

## Fields

| Field | Type | Default | Meaning |
|---|---|---|---|
| `url` | string | required | Request URL. `endpoint` is not read. |
| `method` | string | `GET` | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` or `OPTIONS`, in capitals. |
| `headers` | map | `{}` | Request headers. Non-string values are turned into strings. |
| `params` | map | `{}` | Query string parameters. Non-string values are turned into strings. |
| `json` | any | none | JSON body. |
| `form` | map | none | Form-encoded body. |
| `body` | any | none | Raw body. Used only when `json` and `form` are absent. |
| `timeout_seconds` | integer | 30 | Request timeout. |
| `follow_redirects` | boolean | `true` | Follow redirects. |
| `response_type` | string | `json` | `json`, `text` or `binary`. |
| `auth` | string or map | none | A credential alias, or a map with `type` (`bearer`, `basic`, `api_key` or `gcp_adc`) and `credential: <alias>`. |

The tool has no `retry`, `payload` or `endpoint` field, and keys it does not know are
ignored.

## Result

```json
{ "status_code": 200, "headers": { "...": "..." }, "data": { "...": "parsed body" }, "body": { "...": "same as data" } }
```

- In `set:` and `next.arcs[].when` on the same step: `{{ output.data.<field> }}`,
  `{{ output.status_code }}`.
- In a later step: `{{ fetch_user.data.<field> }}`.
- A status outside 200–299 makes the call an error (`HTTP <code> response`), and the step
  fails unless a policy handles it.

## Retry

Retry is a policy, and policies run only in a tool list. Inside a policy, `output.data`
is the whole result above, so the status code is `output.data.status_code`:

```yaml
- step: fetch_report
  tool:
    - get:
        kind: http
        method: GET
        url: "{{ workload.api_url }}/report"
        spec:
          policy:
            rules:
              - when: "{{ output.status == 'error' and output.data.status_code in [429, 500, 502, 503, 504] }}"
                then: { do: retry, attempts: 5, backoff: exponential, delay: 2 }
              - when: "{{ output.status == 'error' }}"
                then: { do: fail }
              - else:
                  then: { do: continue, set: { ctx.report_id: "{{ output.data.data.id }}" } }
  next:
    arcs:
      - step: end
```

## Auth

- `auth: my_token` with a `bearer` credential sends `Authorization: Bearer <token>`.
- `api_key` and `basic` credentials work the same way.
- `auth: { type: gcp_adc }` uses Google application default credentials.
- `Authorization: "Bearer {{ keychain.example_api.api_key }}"` works when the playbook
  declares that keychain entry.

See [Tools overview](/docs/reference/tools/#credentials).

## Pagination

There is no `loop.pagination` block. Page through an API with a tool list and
`do: jump`. See [Pagination patterns](/docs/examples/pagination/pagination-patterns).
