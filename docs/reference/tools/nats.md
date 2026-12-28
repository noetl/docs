---
sidebar_position: 9
title: NATS Tool
description: Operations and fields for kind nats (KV, Object Store, JetStream)
---

# NATS Tool

`kind: nats` runs one NATS operation. Source: `noetl-tools/src/tools/nats.rs` (4.7.1).

## Example

```yaml
- step: cache_session
  tool:
    kind: nats
    auth: nats_main
    operation: kv_put
    bucket: sessions
    key: "{{ workload.session_id }}"
    value:
      user_id: "{{ workload.user_id }}"
  next:
    arcs:
      - step: end
```

## Operations

| Group | Operations |
|---|---|
| Key/value | `kv_get`, `kv_put` (with `ttl`), `kv_delete`, `kv_keys`, `kv_purge` |
| Object store | `object_get`, `object_put`, `object_delete`, `object_list`, `object_info` |
| JetStream | `js_publish`, `js_consume`, `js_get_msg`, `js_stream_info` |

Any other `operation` fails with the list above.

`js_consume` is a bounded pull. It fetches up to `batch` messages from the durable
`consumer`, waits at most `timeout_ms` (capped at 5000), and returns what it got, which
may be an empty list. There are no long-lived subscriptions; use `kind: subscription` or a
scheduled playbook for a feed.

## Fields

| Field | Used by |
|---|---|
| `url`, `user`, `password`, `token` | connection; or `auth: <alias>` with a `nats` credential |
| `operation` | all; required |
| `bucket`, `key`, `value`, `ttl`, `pattern` | key/value |
| `name`, `data`, `encoding`, `description` | object store |
| `stream`, `subject`, `headers`, `seq`, `last`, `consumer`, `batch`, `timeout_ms`, `ack` | JetStream |

The NATS JetStream object store operations above still work in this version. There is
no `s3` tool kind; for GCS or S3-compatible object storage in the local CLI runtime
(`noetl run ... -r local`), see [Object Store tool (local CLI)](/docs/reference/tools/object_store)
(`kind: object_store`, `provider: gcs | s3`).

## See also

- [Object Store tool (local CLI)](/docs/reference/tools/object_store)
- [Tools overview](/docs/reference/tools/)
