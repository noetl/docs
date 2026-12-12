---
sidebar_position: 12
title: Subscription Tool (Pub/Sub)
description: Pub/Sub publish and extend operations of kind subscription, next to poll, ack, nack and term (noetl-tools 6.4.0, noetl cli v9.21.0)
---

# Subscription Tool: Google Pub/Sub

`kind: subscription` with `source: pubsub` runs one bounded Pub/Sub operation as a step. Since
**noetl-tools 6.4.0** (used by **noetl cli v9.21.0**, [#183](https://github.com/noetl/cli/pull/183))
it has two more operations next to `poll`, `ack`, `nack` and `term`:

| `operation` | REST call | Purpose |
|---|---|---|
| `poll` (default) | `subscriptions:pull` | Bounded drain |
| `ack` / `term` | `subscriptions:acknowledge` | Dispose `ack_ids` of an `ack: defer` poll |
| `nack` (alias `nak`) | `subscriptions:modifyAckDeadline` | Redeliver |
| `publish` | `topics:publish` | Publish one message or a batch |
| `extend` (aliases `modify_ack_deadline`, `lease_extend`) | `subscriptions:modifyAckDeadline` | Keep the lease of an `ack: defer` poll alive, or release it with `0` |

Sources: the noetl-tools
[docs/subscription-pubsub.md](https://github.com/noetl/tools/blob/v6.4.0/docs/subscription-pubsub.md)
(v6.4.0), which holds the full contract, and the cli repository's
[docs/subscription-pubsub.md](https://github.com/noetl/cli/blob/v9.21.0/docs/subscription-pubsub.md)
and [examples/pubsub/publish_extend_ack.yaml](https://github.com/noetl/cli/blob/v9.21.0/examples/pubsub/publish_extend_ack.yaml)
(v9.21.0). This page covers the Pub/Sub operations only. The tool also reads `nats`, `kafka` and
`timer` sources; for a long-lived subscription use `kind: Subscription` with `noetl subscribe`.

:::note[Which runtime]
The local runtime (`noetl run -r local`) has publish and extend from noetl cli v9.21.0. noetl/worker
v7.0.7 and later have them (v7.0.7 pins noetl-tools 6.4.0). The worker the
[tools overview](/docs/reference/tools/) documents (noetl-tools 4.7.1) does not have them.
:::

## Publish and extend

```yaml
- step: emit
  tool:
    kind: subscription
    source: pubsub
    operation: publish
    project: my-project          # short names need it; a full path does not
    topic: orders                # required; no "subscription" for a publish
    data: { order_id: 42 }
    attributes: { kind: order.created }
    ordering_key: customer-7

- step: keep_lease
  tool:
    kind: subscription
    source: pubsub
    operation: extend            # or modify_ack_deadline / lease_extend
    project: my-project
    subscription: orders-worker
    ack_ids: "{{ drain.ack_ids }}"   # from an earlier poll with ack: defer
    ack_deadline_seconds: 120        # 0..=600; 0 releases for redelivery
```

A runnable playbook that publishes, polls with `ack: defer`, extends and acks is
[`examples/pubsub/publish_extend_ack.yaml`](https://github.com/noetl/cli/blob/v9.21.0/examples/pubsub/publish_extend_ack.yaml).
It runs against the Pub/Sub emulator with `PUBSUB_EMULATOR_HOST` set. Right after a publish, a poll
can return nothing; `extend` then has no `ack_ids` and fails, so guard that arc in a real playbook.

## Keys

| Key | Used by |
|---|---|
| `project` | Any Pub/Sub operation, for a short `topic` / `subscription` name |
| `topic` | `publish` (required) |
| `subscription` | `poll`, `ack`, `nack`, `term`, `extend`; **not** `publish` |
| `data`, `data_encoding` | `publish`. `data_encoding` is `utf8` (default; aliases `text`, `utf-8`), `json` or `base64`. `data` is exclusive with `messages` |
| `attributes`, `ordering_key` | `publish`. At most 100 attributes, string values only |
| `messages` | `publish` batch: 1 to 1000 entries of `{data, attributes, ordering_key, data_encoding}` |
| `ack_ids`, `ack_id` | `extend` (at least one id; the two are merged), also `ack`, `nack`, `term` |
| `ack_deadline_seconds` | `extend`, required, `0..=600` |
| `timeout_ms` | `publish` (default 30 s) and `extend` (default 10 s), each capped at 600 s; `poll` is capped at 5 s |
| `endpoint`, `auth` | See [Connection and auth](#connection-and-auth) |

Publish limits are checked before any request is sent: 1000 messages per call, 100 attributes per
message (keys up to 256 bytes, values up to 1024 bytes, no `goog` prefix), ordering keys up to
1024 bytes, and a JSON-encoded request of at most 10,000,000 bytes. Every message needs non-empty
data or non-empty attributes. A publish takes one ordering key: every entry in a batch must have
the same effective `ordering_key` (all the same, or all none). In a batch, set `attributes` and
`ordering_key` on each message, not at the top level. The tool also rejects a top-level key that
looks like a misspelled publish field, and top-level `payload`, `body` and `headers`. That check
is the tool's own, so it applies on a worker. On the local runtime the CLI passes only the known
keys to the tool: other keys are reported as ignored (a `--strict` run refuses them), and the
message is published without them. Only `payload` is rejected there.

The response of a publish is `{status, source, operation: "publish", topic, message_id,
message_ids, published_count, metrics}`. The response of an extend is `{status, source,
operation: "extend", subscription, requested, extended, ack_deadline_seconds, errors, metrics}`;
`operation` is `"extend"` whichever alias was used.

## String values are typed when they are rendered

On the local runtime, strings are rendered once and typed like the worker's command builder (the
same rule the server applies), so `ack_ids: "{{ drain.ack_ids }}"` becomes an array. The typing
reaches every string in `data`, `messages` and `attributes`, literals included:

- `"007"`, or a template holding `02134`, becomes the number `7` / `2134`; `"1.50"` becomes
  `1.5`; `"true"` becomes `true`; `""` and `"null"` become `null`;
- a string that looks like a JSON object or array is parsed, and its spacing and key order
  change when it is published;
- `attributes: { k: "007" }` therefore sends `7` and is rejected, because attributes must be
  strings.

When the bytes of a message must not change, send them as `data_encoding: base64` (a base64 text
is left alone unless it reads as a number, a boolean or null, such as all digits or `true`) or build
the value with structured `data`. The string-only keys (`project`, `topic`, `subscription`,
`data_encoding`, `ordering_key`, `ack_id`) are rendered as plain text locally, while the worker
types them too: an `ordering_key` template holding `7` is the string `7` locally and the number
`7` on the worker, which the tool rejects. Keep such values non-numeric (`customer-7`) so the
playbook behaves the same in both runtimes.

## Connection and auth

- With no `endpoint`, `PUBSUB_EMULATOR_HOST` is used when set, else the real API
  (`pubsub.googleapis.com`) with Application Default Credentials or an `auth:` alias naming a
  stored `{"token": ...}` credential (`noetl credential`).
- An `http://` `endpoint` (or `PUBSUB_EMULATOR_HOST`) is an emulator: **no `Authorization` header
  is ever sent**, even with `auth:`.
- An `https` endpoint whose host is not `pubsub.googleapis.com` or `*.googleapis.com` needs a token
  in `auth:`; ambient credentials are never sent to it.
- Names are validated before anything is sent, so a templated value cannot inject URL syntax into
  the request path. Error messages are redacted: they name the field, never the rejected value.

## Retries: a publish is never repeated

A `publish` that times out, fails after the connection was made, answers 5xx, 408 or 499, or
returns a malformed 2xx body may already have been committed. noetl-tools reports it as
`ToolError::AmbiguousSideEffect`, which its retry engine **never retries**, so a step `retry:`
block cannot publish the message twice. The CLI has no retry loop of its own (`retry:` is handed
to noetl-tools), so the rule holds locally too. Connect failures, definitive 4xx rejections and
configuration errors keep their usual classification, and `extend` and `ack` keep their retries
(they are idempotent).

If you retry a publish yourself, make consumers idempotent, for example by deduplicating on an
attribute.

## A failed in-drain ack

Since noetl-tools 6.4.0, a Pub/Sub `poll` no longer fails when its own acknowledge fails
(`ack: auto` or `on_success`). The step **succeeds** with `acked: false`, the `ack_ids` and an
`ack_error` string, so a step `retry:` does not cover it, and the messages will be delivered
again.

- **In a playbook**, the step logs a warning (`in-drain ack failed`). Check
  `{{ <step>.ack_error }}` or `{{ <step>.acked }}` and `ack` the `ack_ids` yourself, or keep the
  downstream steps idempotent.
- **In `noetl subscribe`**, the runtime acknowledges the handles once more before it dispatches the
  batch. Whether that retry works or not, the batch is processed (a warning says which), and a
  batch that stays un-acked is delivered again, so keep the dispatched playbook idempotent.

## Bundles

`noetl compile` records `subscription` in `capabilities.tools`. The capability check is by tool kind
only: the topic, subscription and endpoint are not host-checked. See
[Bundles, signing and capabilities](/docs/cli/bundles).

## See also

- [Pub/Sub push webhooks](/docs/cli/pubsub-push-webhooks) (the push direction, on `noetl serve`)
- [Tools overview](/docs/reference/tools/)
