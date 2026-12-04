---
sidebar_position: 1
title: HTTP to PostgreSQL
description: Transfer data from HTTP APIs to PostgreSQL databases
---

# HTTP to PostgreSQL Data Transfer

This page shows several ways to move data from an HTTP API into PostgreSQL. Every
playbook here passes the server's validator (server v3.165.5). They use the format the
server accepts: `apiVersion: noetl.io/v2`, a step named `start`, a `tool` with a `kind`
on every step, and `next.arcs` for routing.

`pg_demo` is a credential of type `postgres`, registered on the server. The worker fills in
host, port, user, password and database from it (`auth: pg_demo`).

## Pattern overview

| Pattern | Best for |
|---|---|
| Transfer tool | Plain field mapping, no code |
| Python transform | Custom cleanup and validation before the insert |
| Loop | One insert per record, per-record failures |
| Direct SQL | Keeping the raw JSON |
| Paginated API | APIs that return the data in pages |
| Fan-out | Writing the same data to two places in parallel |

## Transfer tool

`kind: transfer` reads the rows and writes them in chunks, in one step:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: http_to_postgres_transfer
  path: data_transfer/http_to_postgres_transfer

workload:
  api_url: "https://jsonplaceholder.typicode.com/posts"
  target_table: "public.posts"

workflow:
  - step: start
    tool:
      kind: transfer
      source:
        type: http
        url: "{{ workload.api_url }}"
        method: GET
      target:
        type: postgres
        auth: pg_demo
        table: "{{ workload.target_table }}"
        mapping:
          post_id: id
          user_id: userId
          title: title
          body: body
      chunk_size: 500
      mode: append
    next:
      arcs:
        - step: end

  - step: end
    tool:
      kind: noop
```

- `mapping` goes under `target`. Its keys are target columns; its values are source fields.
- `mode` is `append` (default) or `replace` (clears the table first). `upsert` is
  accepted but currently writes like `append`, so re-running this playbook adds duplicate rows
  unless the table has a unique key.
- If the rows sit inside the response, for example under `{"data": [...]}`, set
  `source.data_path`.

See the [Transfer tool reference](/docs/reference/tools/transfer) for the supported
source and target pairs.

## Python transform

Fetch, clean up in Python, then insert the whole batch with one statement:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: http_to_postgres_python
  path: data_transfer/http_to_postgres_python

workload:
  api_url: "https://jsonplaceholder.typicode.com/posts"

workflow:
  - step: start
    tool:
      kind: http
      method: GET
      url: "{{ workload.api_url }}"
    next:
      arcs:
        - step: transform_data

  - step: transform_data
    tool:
      kind: python
      input:
        posts: "{{ start.data }}"
      code: |
        def main(posts):
            records = []
            for post in posts:
                if not post.get("id") or not post.get("title"):
                    continue
                body = post.get("body", "")
                records.append({
                    "post_id": post["id"],
                    "user_id": post.get("userId", 0),
                    "title": post["title"][:255],
                    "body": body[:1000],
                    "word_count": len(body.split()),
                })
            return {"records": records, "count": len(records)}
    next:
      arcs:
        - step: insert_data

  - step: insert_data
    tool:
      kind: postgres
      auth: pg_demo
      query: |
        INSERT INTO public.posts (post_id, user_id, title, body, word_count)
        SELECT (p->>'post_id')::int, (p->>'user_id')::int, p->>'title', p->>'body',
               (p->>'word_count')::int
        FROM jsonb_array_elements($1::text::jsonb) p
        ON CONFLICT (post_id) DO UPDATE SET
          title = EXCLUDED.title, body = EXCLUDED.body, word_count = EXCLUDED.word_count
      params: ["{{ transform_data.records | tojson }}"]
    next:
      arcs:
        - step: end

  - step: end
    tool:
      kind: noop
```

- An `http` result is `{status_code, headers, data, body}`; `{{ start.data }}` is the parsed
  response body.
- The Python `main(**input)` return value is the step result, so the next step reads
  `{{ transform_data.records }}`.
- The batch goes in as a single `$1` parameter. It is not pasted into the SQL, so quotes
  in the data cannot break the statement.
- Parameters are bound with their JSON type: a whole number binds as `bigint`, a decimal
  as `double precision`, `true`/`false` as `boolean`, and anything else as text. Postgres
  does not convert a bound value to another type, so cast in SQL: write `$1::bigint` when
  the column is `integer`, and `$1::text::jsonb` for JSON. A rendered value that looks like a
  number becomes a number, even when the template is quoted, and an empty string becomes
  `NULL`.
- An `INSERT` without a `SELECT`/`WITH` at the start returns `{affected_rows}`. To get rows
  back, wrap it: `WITH ins AS (INSERT … RETURNING post_id) SELECT post_id FROM ins`.

## Loop

Insert one record per iteration:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: http_to_postgres_loop
  path: data_transfer/http_to_postgres_loop

workload:
  api_url: "https://jsonplaceholder.typicode.com/posts"

workflow:
  - step: start
    tool:
      kind: http
      method: GET
      url: "{{ workload.api_url }}"
    next:
      arcs:
        - step: insert_posts

  - step: insert_posts
    loop:
      in: "{{ start.data }}"
      iterator: post
      spec:
        mode: sequential
    tool:
      kind: postgres
      auth: pg_demo
      query: |
        INSERT INTO public.posts (post_id, user_id, title, body)
        VALUES ($1::bigint, $2::bigint, $3, $4)
        ON CONFLICT (post_id) DO UPDATE SET title = EXCLUDED.title, body = EXCLUDED.body
      params:
        - "{{ iter.post.id }}"
        - "{{ iter.post.userId }}"
        - "{{ iter.post.title }}"
        - "{{ iter.post.body }}"
    next:
      arcs:
        - step: end
          when: "{{ event.name == 'loop.done' }}"

  - step: end
    tool:
      kind: noop
```

- `mode` goes under `loop.spec`. Use `parallel` to dispatch every item at once.
- The loop step's arcs are evaluated when the loop finishes (`loop.done`).

## Direct SQL

Store the raw response as one JSONB row:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: http_to_postgres_direct
  path: data_transfer/http_to_postgres_direct

workload:
  api_url: "https://jsonplaceholder.typicode.com/posts"

workflow:
  - step: start
    tool:
      kind: http
      method: GET
      url: "{{ workload.api_url }}"
    next:
      arcs:
        - step: bulk_insert

  - step: bulk_insert
    tool:
      kind: postgres
      auth: pg_demo
      query: "INSERT INTO public.posts_raw (data, fetched_at) VALUES ($1::text::jsonb, NOW())"
      params: ["{{ start.data | tojson }}"]
    next:
      arcs:
        - step: end

  - step: end
    tool:
      kind: noop
```

## Paginated API

There is no `loop.pagination` block. Page through an API with a tool list and policy rules
(`do: jump`), then save what was collected:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: paginated_api_transfer
  path: data_transfer/paginated_api

workload:
  api_base: "https://api.example.com"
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
          url: "{{ workload.api_base }}/items"
          params:
            page: "{{ iter.page }}"
            per_page: 100
          spec:
            policy:
              rules:
                - when: "{{ output.status == 'error' }}"
                  then: { do: retry, attempts: 3, backoff: exponential, delay: 1.0 }
                - when: "{{ output.data.data.meta.has_more and iter.page < workload.max_pages }}"
                  then:
                    do: jump
                    to: get_page
                    set:
                      iter.items: "{{ iter.items + output.data.data.items }}"
                      iter.page: "{{ iter.page + 1 }}"
                - else:
                    then:
                      do: break
                      set:
                        ctx.items: "{{ iter.items + output.data.data.items }}"
    next:
      arcs:
        - step: insert_items

  - step: insert_items
    tool:
      kind: postgres
      auth: pg_demo
      query: |
        INSERT INTO public.items (id, name, value, updated_at)
        SELECT (item->>'id')::int, item->>'name', (item->>'value')::numeric, NOW()
        FROM jsonb_array_elements($1::text::jsonb) item
        ON CONFLICT (id) DO UPDATE SET
          name = EXCLUDED.name, value = EXCLUDED.value, updated_at = EXCLUDED.updated_at
      params: ["{{ ctx.items | tojson }}"]
    next:
      arcs:
        - step: end

  - step: end
    tool:
      kind: noop
```

Inside a policy rule `output` is an envelope: `output.status` is `success` or `error`,
and `output.data` is the whole tool result, so a response body field is
`output.data.data.<field>`. [Pagination Patterns](/docs/examples/pagination/pagination-patterns)
explains why the counter lives in `iter.*` and covers offset and cursor APIs.

## Fan-out to two databases

An inclusive router starts every matching arc, so both inserts run in parallel:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: http_to_multi_db
  path: data_transfer/multi_db

workload:
  api_url: "https://api.example.com/data"

workflow:
  - step: start
    tool:
      kind: http
      method: GET
      url: "{{ workload.api_url }}"
    next:
      spec: { mode: inclusive }
      arcs:
        - step: postgres_insert
        - step: duckdb_insert

  - step: postgres_insert
    tool:
      kind: postgres
      auth: pg_primary
      query: "INSERT INTO app_data.records (data, source) VALUES ($1::text::jsonb, 'api')"
      params: ["{{ start.data | tojson }}"]

  - step: duckdb_insert
    tool:
      - create_table:
          kind: duckdb
          db_path: /data/analytics.duckdb
          query: "CREATE TABLE IF NOT EXISTS ingested (payload JSON, ingested_at TIMESTAMP)"
      - insert_row:
          kind: duckdb
          db_path: /data/analytics.duckdb
          query: "INSERT INTO ingested VALUES (?::JSON, current_timestamp)"
          params: ["{{ start.data | tojson }}"]
```

The DuckDB statements are two items of a tool list because a query with `params` is run
as a single statement; only a query without `params` is split on `;`.

A step with no `next` ends its branch, and the execution completes when both branches
are done. The `duckdb` step needs a worker built with DuckDB support; on a stub build it
fails.

## Error handling

There is no step-level `retry:` block. Retries are policy rules on a tool-list item. A
policy on a single tool is not applied, so wrap the call in a one-item list:

```yaml
- step: fetch_data
  tool:
    - fetch:
        kind: http
        method: GET
        url: "{{ workload.api_url }}"
        spec:
          policy:
            rules:
              - when: "{{ output.status == 'error' and output.data.status_code in [429, 500, 502, 503] }}"
                then: { do: retry, attempts: 3, backoff: exponential, delay: 1.0 }
              - when: "{{ output.status == 'error' }}"
                then: { do: fail }
              - else:
                  then: { do: continue }
  next:
    arcs:
      - step: process_data
```

A step whose command fails does not follow its arcs; the execution ends `FAILED`. To route
to a handler instead, finish the list successfully (`do: break`) after you record the
error with `set:`, then branch on that value in `next.arcs`.

## Performance tips

1. **Insert in batches**: pass a JSON array as one parameter and expand it with
   `jsonb_array_elements`.
2. **Use the transfer tool** for plain copies; it writes in chunks (`chunk_size`).
3. **Parallel loops**: `loop.spec.mode: parallel` dispatches every item at once.
   `max_in_flight` does not throttle anything yet.
4. **Page sizes**: balance the API's limits against the size of the context you carry.

## See also

- [HTTP tool reference](/docs/reference/tools/http)
- [PostgreSQL tool reference](/docs/reference/tools/postgres)
- [Transfer tool reference](/docs/reference/tools/transfer)
- [Pagination Patterns](/docs/examples/pagination/pagination-patterns)
