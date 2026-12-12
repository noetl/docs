---
sidebar_position: 6
title: Pub/Sub Push Webhooks
description: Receive Google Cloud Pub/Sub push deliveries on a noetl serve webhook route with Google OIDC auth (noetl cli v9.20.0 and later)
---

# Pub/Sub Push Webhooks

From **noetl cli v9.20.0** ([#168](https://github.com/noetl/cli/pull/168)), a
`noetl serve --webhooks` route can receive Google Cloud Pub/Sub **push** deliveries. A push
subscription POSTs each message, with an OIDC token that Google signs for a service account you
choose. The route checks the token (`auth.kind: google_oidc`), decodes the push envelope
(`format: pubsub_push`), runs the playbook on the message, and answers with an ack or a nack.

This page follows the cli repository's
[pubsub-push-cloud-run.md](https://github.com/noetl/cli/blob/v9.21.0/docs/pubsub-push-cloud-run.md)
and the README's webhook section at v9.21.0, checked against the source. For the general webhook
options (other auth kinds, rate limits, idempotency headers, async routes) see the
[README](https://github.com/noetl/cli/blob/v9.21.0/README.md).

:::note
This is the **push** path: Pub/Sub calls your `noetl serve` instance. To pull from a
subscription, use `noetl subscribe` or a `kind: subscription` step (see
[Subscription tool](/docs/reference/tools/subscription)).
:::

## The route

```yaml
metadata:
  expose:
    webhook:
      path: orders/events                       # POST /hooks/orders/events
      format: pubsub_push
      auth:
        kind: google_oidc
        service_accounts: [orders-push@PROJECT.iam.gserviceaccount.com]
        audience: https://orders-webhooks-abc123-uc.a.run.app/hooks/orders/events
      timeout: 30
      input_schema:                             # checks the decoded message data
        type: object
        required: [order_id, status]
        properties:
          order_id: { type: string }
          status: { enum: [received, paid, shipped, cancelled] }
```

Serve it with `noetl serve --webhooks --playbooks <dir>`. Add `--public-url <URL>` when the route
has no `audience` (see below). Routes must be `mode: sync`: a `202` would ack the message before
the run, so a failed run would never be redelivered.

| Field | Meaning |
|---|---|
| `format: pubsub_push` | Body is a Pub/Sub push envelope |
| `auth.kind: google_oidc` | The caller sends a Google-signed ID token |
| `auth.service_accounts` | The token's verified `email` must be in this list |
| `auth.audience` | Expected `aud`. Default: `--public-url` followed by `/hooks/<route>` |
| `input_schema` | Checks the decoded message data (`$` is `message.data`) |
| `pubsub.wrapper` | `envelope` (default) or `none` for a subscription created with `--push-no-wrapper` |
| `pubsub.attribute_headers` | With `wrapper: none` only: request headers to keep as attributes |

### What the playbook receives

The playbook gets typed values, with every string defanged (`{{` becomes `{ {`) and nothing
template-rendered:

| Workload key | Value |
|---|---|
| `workload.message.data` | The message data: decoded JSON when it parses, else the text |
| `workload.message.attributes` | The attributes (strings) |
| `workload.message.message_id` | The message id |
| `workload.message.publish_time` | The publish time (RFC 3339, as sent) |
| `workload.message.ordering_key` | The ordering key, when set |
| `workload.message.delivery_attempt` | The delivery attempt (only with a dead-letter topic) |
| `workload.subscription` | `projects/PROJECT/subscriptions/NAME` |

## Token verification

A request is accepted only with a valid Google ID token:

- an RS256 signature from Google's keys;
- `iss` is `accounts.google.com` (with or without `https://`);
- `exp` and `iat` are valid, with 60 s of skew;
- `aud` equals the route's audience;
- `email_verified` is true and `email` is in `service_accounts`.

The audience is never read from the request's `Host` header. Without `audience`, the route needs
`--public-url`, else it is refused. Use the same value for `--push-auth-token-audience` on the
subscription: if you leave that flag out, Pub/Sub uses the push endpoint URL, which matches the
default only when the endpoint uses the same URL as `--public-url`. A Cloud Run service has two
`run.app` URLs (and maybe a custom domain), and a mismatch answers `401` on every push.

Every failure is the same `401` to the caller. With no usable key set the route answers `503`.
The reason code (`bad_aud`, `expired`, `email_not_allowed`, `signature_removed`, ...) is logged at
`RUST_LOG=noetl=debug`, never the token or its claims.

## Acks, nacks and idempotency

Pub/Sub treats `102`, `200`, `201`, `202` and `204` as an ack. Anything else is a nack, and the
message is redelivered with backoff.

| Outcome | Status | Pub/Sub |
|---|---|---|
| The run finished | `204` | ack |
| A redelivery of a message that already ran | `200` (replayed, no run) | ack |
| The run failed | `500` | redelivered |
| Timeout | `504` | redelivered |
| Busy, draining, or the keys cannot be fetched | `503` / `429` | redelivered |
| A redelivery while the first run is still going | `409` | redelivered later |
| A bad token | `401` | redelivered (fix the setup) |
| A malformed envelope, or message data that is not UTF-8 | `400` | redelivered until dead-lettered |
| A message id reused with different data | `422` | redelivered |
| Data fails `input_schema` | `422` | redelivered until dead-lettered |

Pub/Sub delivers at least once. A `pubsub_push` route keys on the message id (scoped by
subscription) by default, and remembers ids for 24 h unless `idempotency: {ttl_secs}` says
otherwise. A failed run releases its key, so the redelivery runs. The ids live per instance (in
memory, or in a `--task-db` file), so with several instances a message can still run twice: keep
the playbook's writes idempotent too. With `wrapper: none` and no write-metadata there is no
message id, so there is no idempotency key.

Each `409` counts toward a dead-letter topic's `--max-delivery-attempts`. Keep the route's
`timeout` below the subscription's ack deadline, and Cloud Run's request timeout above both.

## Check the setup before you deploy

```bash
noetl serve --webhooks --playbooks ./playbooks --check --offline
```

`--check` does not serve: it reports what would be served (routes, auth, the local preflight of
each playbook) and exits non-zero on any problem. `--offline` skips resolving route credentials,
for an image build without deploy-time access. The check refuses a `google_oidc` route with
neither `audience` nor `--public-url`.

## The push subscription

The commands below are examples for your own project. `PROJECT`, `PROJECT_NUMBER` and the URL
are placeholders; nothing here builds or deploys for you.

```bash
# The identity Pub/Sub signs push tokens for (the route's service_accounts)
gcloud iam service-accounts create orders-push --project PROJECT

# Let the Pub/Sub service agent mint OIDC tokens for it
gcloud iam service-accounts add-iam-policy-binding \
  orders-push@PROJECT.iam.gserviceaccount.com \
  --member "serviceAccount:service-PROJECT_NUMBER@gcp-sa-pubsub.iam.gserviceaccount.com" \
  --role roles/iam.serviceAccountTokenCreator

gcloud pubsub subscriptions create orders-push \
  --project PROJECT --topic orders \
  --push-endpoint https://orders-webhooks-abc123-uc.a.run.app/hooks/orders/events \
  --push-auth-service-account orders-push@PROJECT.iam.gserviceaccount.com \
  --push-auth-token-audience https://orders-webhooks-abc123-uc.a.run.app/hooks/orders/events \
  --ack-deadline 60 \
  --dead-letter-topic orders-dead-letter --max-delivery-attempts 5
```

With `--push-no-wrapper` (and `--push-no-wrapper-write-metadata`), set `pubsub: {wrapper: none}`
on the route. The message id, publish time, subscription and ordering key then come from the
`x-goog-pubsub-*` headers, and only the attributes named in `pubsub.attribute_headers` are kept.

Without a dead-letter topic, Pub/Sub redelivers a message that keeps failing until it expires
(7 days by default), including a malformed message or one that fails `input_schema`. The full
walkthrough (Cloud Run deploy, `run.invoker` binding, dead-letter permissions) is in the
[source guide](https://github.com/noetl/cli/blob/v9.21.0/docs/pubsub-push-cloud-run.md).

### Cloud Run and the token

With `--no-allow-unauthenticated`, Cloud Run's front end checks the same token before the request
reaches the container. The route checks it again. A service account's token in `Authorization`
reaches the container intact. Cloud Run replaces the signature with `SIGNATURE_REMOVED_BY_GOOGLE`
for a user account's token and for a token sent in `X-Serverless-Authorization`, and the route
refuses such a token (every push gets `401` with reason `signature_removed`). Check the token in
one place only: either deploy with `--allow-unauthenticated` and let the route check it, or
remove `google_oidc` from the route and rely on Cloud Run IAM.

## Operating notes

- **Keys.** Google's JWKS is fetched at startup and kept for its `Cache-Control: max-age`. A
  token with an unknown `kid` refetches it, at most every 30 s. If Google cannot be reached, the
  keys already held keep working for 6 h past their expiry.
- **Captured tokens.** A token is not bound to the request. Whoever holds one can send new
  messages, with new ids and any data, to every route that accepts its audience until it expires
  (an hour). Never log `Authorization` headers, give each route its own audience (the default
  does), and keep Cloud Run IAM in front where you can.
- **Crashes.** A message whose run was going when an instance stopped is redelivered and runs
  again, also with `--task-db`.
- **Ordering.** With an ordering key, Pub/Sub pushes one message per key at a time and waits for
  the ack, so a slow route slows that key.

## See also

- [Subscription tool: publish and extend](/docs/reference/tools/subscription)
- [Bundles, signing and capabilities](/docs/cli/bundles) (serve a signed bundle with `--bundle`)
