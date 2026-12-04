---
sidebar_position: 1
title: Pagination Patterns
description: Page through an HTTP API with a tool list, policy rules and do jump
---

# Pagination Patterns

There is no `loop.pagination` block, and no `continue_while`, `next_page`,
`merge_strategy` or `max_iterations` keys. The server's parser ignores `loop` keys other
than `in`, `iterator`, `cursor` and `spec`, and the http tool has no `retry` or `endpoint`
field.

To page through an API, put the request in a **tool list**. The worker runs the list as one
`task_sequence`, and the request item's policy rules decide what happens next:

- `do: jump` with `to: <label>` requests the next page;
- `then.set` keeps the page number and the collected items in `ctx`;
- `do: break` ends the list.

Sources: `noetl-tools/src/tools/task_sequence.rs` (4.7.1, the version noetl/worker v6.19.2
pins) and the server's parser (v3.165.5). Each example below passes the server's
`/api/dsl/validate` check.

## Page-number pagination

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: paginated_fetch
  path: examples/pagination/paginated_fetch

workload:
  api_url: "https://api.example.com"
  page_size: 10
  max_pages: 50

workflow:
  - step: start
    tool:
      - init:
          kind: noop
          spec:
            policy:
              rules:
                - else:
                    then:
                      do: continue
                      set:
                        iter.page: 1
                        iter.items: []
      - get_page:
          kind: http
          method: GET
          url: "{{ workload.api_url }}/assessments"
          params:
            page: "{{ iter.page }}"
            pageSize: "{{ workload.page_size }}"
          spec:
            policy:
              rules:
                - when: "{{ output.status == 'error' }}"
                  then: { do: retry, attempts: 3, backoff: exponential, delay: 1 }
                - when: "{{ output.data.data.paging.hasMore and iter.page < workload.max_pages }}"
                  then:
                    do: jump
                    to: get_page
                    set:
                      iter.items: "{{ iter.items + output.data.data.data }}"
                      iter.page: "{{ iter.page + 1 }}"
                - else:
                    then:
                      do: break
                      set:
                        ctx.items: "{{ iter.items + output.data.data.data }}"
    next:
      arcs:
        - step: report

  - step: report
    tool:
      kind: python
      input:
        items: "{{ ctx.items }}"
      code: |
        result = {"count": len(items)}
    next:
      arcs:
        - step: end

  - step: end
    tool:
      kind: noop
```

The API in this example answers:

```json
{
  "data": [{"id": 1, "name": "Item 1"}, {"id": 2, "name": "Item 2"}],
  "paging": {"page": 1, "pageSize": 10, "hasMore": true, "total": 35}
}
```

How it works:

- Inside a policy, `output.data` is the whole http result, `{status_code, headers, data,
  body}`. The JSON body is therefore `output.data.data`, and the page's items are
  `output.data.data.data`.
- The `iter.page < workload.max_pages` test is the safety limit; nothing else stops a
  `jump` loop.
- `then.set` values are written to the running context of the list. They are also sent
  back to the server, so the next step reads `{{ ctx.items }}`.
- The page counter and the partial list live in `iter.*`, not `ctx.*`. The server renders
  a tool-list template before dispatch when it already knows the value. Templates whose
  values it does not know yet are left for the worker, which renders them again before
  each item runs. On a non-loop step the server never knows `iter.page`, so the worker
  re-renders `{{ iter.page }}` after each jump. `ctx.page` can be known to the server, for
  example on a re-run, and would then be fixed at the value from dispatch time.
- An `else:` rule needs its `then:` nested under it (`else: { then: { ... } }`).

## Offset pagination

Only the parameters and the condition change:

```yaml
      - get_page:
          kind: http
          method: GET
          url: "{{ workload.api_url }}/users"
          params:
            offset: "{{ iter.offset }}"
            limit: 100
          spec:
            policy:
              rules:
                - when: "{{ output.status == 'error' }}"
                  then: { do: retry, attempts: 3, backoff: exponential, delay: 1 }
                - when: "{{ output.data.data.has_more }}"
                  then:
                    do: jump
                    to: get_page
                    set:
                      iter.items: "{{ iter.items + output.data.data.data }}"
                      iter.offset: "{{ iter.offset + 100 }}"
                - else:
                    then:
                      do: break
                      set:
                        ctx.items: "{{ iter.items + output.data.data.data }}"
```

Initialise `iter.offset: 0` in the `init` item instead of `iter.page`.

## Cursor pagination

```yaml
      - get_page:
          kind: http
          method: GET
          url: "{{ workload.api_url }}/events"
          params:
            cursor: "{{ iter.cursor }}"
            limit: 100
          spec:
            policy:
              rules:
                - when: "{{ output.status == 'error' }}"
                  then: { do: retry, attempts: 3, backoff: exponential, delay: 1 }
                - when: "{{ output.data.data.next_cursor }}"
                  then:
                    do: jump
                    to: get_page
                    set:
                      iter.items: "{{ iter.items + output.data.data.events }}"
                      iter.cursor: "{{ output.data.data.next_cursor }}"
                - else:
                    then:
                      do: break
                      set:
                        ctx.items: "{{ iter.items + output.data.data.events }}"
```

Initialise `iter.cursor: ""` in the `init` item.

## Retry

The first rule in each example retries a failed request. A status outside 200–299 counts
as an error. To retry only some codes, test `output.data.status_code`:

```yaml
- when: "{{ output.status == 'error' and output.data.status_code in [429, 500, 502, 503, 504] }}"
  then: { do: retry, attempts: 5, backoff: exponential, delay: 2 }
```

`retry` defaults to 3 attempts with `backoff: none`, which does not wait between tries.
When the attempts run out, the step fails.

## Paginating per item of a loop

Put the same tool list, `init` item included, on a step with `loop:`. Each iteration runs
its own list, and the item is `{{ iter.<iterator> }}`:

```yaml
- step: fetch_endpoint
  loop:
    in: "{{ workload.api_endpoints }}"
    iterator: endpoint
    spec:
      mode: sequential
  tool:
    - init:
        kind: noop
        spec:
          policy:
            rules:
              - else:
                  then: { do: continue, set: { iter.page: 1 } }
    - get_page:
        kind: http
        method: GET
        url: "{{ iter.endpoint.url }}"
        params:
          page: "{{ iter.page }}"
        spec:
          policy:
            rules:
              - when: "{{ output.data.data.hasMore }}"
                then:
                  do: jump
                  to: get_page
                  set:
                    iter.page: "{{ iter.page + 1 }}"
              - else:
                  then: { do: break }
  next:
    arcs:
      - step: end
        when: "{{ event.name == 'loop.done' }}"
```

The server builds a fresh `iter` for each iteration, holding only the item, `_index` and
`_total`, so `iter.page` always starts unknown and the worker renders it.

## Writing the rows

Write the collected items in a later step, for example with Postgres:

```yaml
- step: save
  tool:
    kind: postgres
    auth: pg_app
    query: |
      INSERT INTO users (id, email)
      SELECT (u->>'id')::int, u->>'email'
      FROM jsonb_array_elements($1::text::jsonb) u
      ON CONFLICT (id) DO UPDATE SET email = EXCLUDED.email
    params: ["{{ ctx.items | tojson }}"]
  next:
    arcs:
      - step: end
```

The result is `{affected_rows}`.

## See also

- [HTTP tool](/docs/reference/tools/http)
