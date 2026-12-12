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
| `expose_response_headers` | list of strings, or one comma-separated string | none | noetl-tools 6.4.1+. Response headers whose raw value is kept in step data even though it would be redacted. See [Response headers](#response-headers). |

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

## Response headers

`headers` in the result is keyed by lower-case header name. When redirects are followed,
these are the headers of the final response.

From **noetl-tools 6.4.1** ([noetl/tools#142](https://github.com/noetl/tools/pull/142),
commit [`b7a9471`](https://github.com/noetl/tools/commit/b7a94710de6cb5b86af5bd586c9da9a524144751),
finding F17), the values of credential-bearing response headers are replaced with the
string `REDACTED` before they reach step data and the event store. The key stays, so a
playbook can still tell that the header was sent. Before 6.4.1 every value was stored
verbatim.

:::note[Worker version]
noetl/worker v7.0.7 pins `noetl-tools = "=6.4.0"`, so the redaction and
`expose_response_headers` are not in that worker. They reach the worker with its next
noetl-tools bump to 6.4.1 or later.
:::

Names are compared case-insensitively, with `_` treated as `-` (`x_auth_token` is
`x-auth-token`). Redacted by default:

- the exact names `set-cookie`, `set-cookie2`, `cookie`, `authorization`,
  `proxy-authorization`, `www-authenticate`, `proxy-authenticate`,
  `authentication-info`, `proxy-authentication-info`, `x-auth-token`, `x-access-token`,
  `x-refresh-token`, `x-session-token`, `x-csrf-token`, `x-xsrf-token`, `x-api-key`,
  `apikey`, `x-apikey`, `x-amz-security-token`, `x-goog-upload-url`, `mcp-session-id`,
  `session-id`, `sessionid`, `x-session-id` and `x-sessionid`;
- any name with a non-empty prefix that ends in `-token`, `-secret`, `-password`,
  `-api-key`, `-session-id` or `-authorization`. This also catches pagination headers
  such as `x-next-page-token`, and `x-amzn-remapped-authorization`.

Other headers keep their value. A header sent several times is one entry holding its last
value; a repeated sensitive header is a single `REDACTED`. A value with any byte other than
visible ASCII or tab (including valid non-ASCII UTF-8) becomes an empty string unless it
is redacted.

URL-bearing headers (`Location`, `Content-Location`, `Link`, `Refresh`,
`Operation-Location`, `Azure-AsyncOperation`) are passed through unmodified. They may
carry signed or tokenised URLs (an OAuth `code`, a pre-signed query string, a page
token), and those are persisted as they are.

### Opting in: `expose_response_headers`

A flow that needs one of these values in a later step, such as a cookie session or the
SAP OData `X-CSRF-Token: Fetch` round trip, lists the headers on that step. Names are
trimmed and compared like the redaction check. A single comma-separated string
(`"x-csrf-token, set-cookie"`) works too.

```yaml
- step: fetch_csrf
  tool:
    kind: http
    url: https://sap.example.com/odata/Orders
    headers:
      X-CSRF-Token: Fetch
    expose_response_headers: [x-csrf-token, set-cookie]
```

An exposed header sent several times keeps every value, in order, joined with a newline
(`"\n"`), not a comma, because a `Set-Cookie` value can itself contain commas.

:::warning
Exposed values are stored unredacted in step data and persisted into the event store,
where anyone who can read the execution can read them. Expose only what the next step
needs, and prefer short-lived tokens.
:::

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
