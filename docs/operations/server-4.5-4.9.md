---
title: Server 4.5–4.9 Operator Notes
sidebar_label: Server 4.5–4.9 Notes
description: What noetl/server 4.5.0 through 4.9.0 changed for operators — image tags, the durable instance inbox, enrollment tokens, push delivery, compiled rhai, and the shared boolean flag parse.
---

# Server 4.5–4.9 Operator Notes

What `noetl/server` **4.5.0 through 4.9.0** change for someone who deploys and configures
the server. Every fact here was checked against the server source at **v4.9.0**
(commit `added5b`). Release dates are America/Los_Angeles.

| Release | Date | PR | Change | Default |
|---|---|---|---|---|
| 4.5.0 | 2026-12-05 | [server#567](https://github.com/noetl/server/pull/567) | feat(instances): durable inbox — write the task board through to Postgres | off |
| 4.6.0 | 2026-12-05 | [server#600](https://github.com/noetl/server/pull/600) | feat(pbc): compile pure rhai steps into WASM playbooks | not linked into the server binary |
| 4.7.0 | 2026-12-05 | [server#568](https://github.com/noetl/server/pull/568) | feat(instances): enrollment tokens — trust new instances without editing the allowlist | off |
| 4.8.0 | 2026-12-05 | [server#569](https://github.com/noetl/server/pull/569) | feat(instances): push delivery to reach:push instances | off |
| 4.8.1 | 2026-12-06 | [server#635](https://github.com/noetl/server/pull/635) | fix(instances): hide untrusted peers from discovery and catalog when the enrolled set is stale | on with the registry |
| 4.9.0 | 2026-12-06 | [server#636](https://github.com/noetl/server/pull/636) | fix(env): one house parse for default-off NOETL_* operational flags | no value changes |

`noetl-orchestrate-core` is 0.3.2 at 4.5.0 and 0.3.3 from 4.6.0 on.

## Images: pin a version tag

Server images are `ghcr.io/noetl/server:<version>`. From **4.4.1** on, each version tag
is a multi-arch manifest for `linux/amd64` and `linux/arm64`, including 4.5.0–4.9.0.

:::warning[Pin a version; do not rely on latest]
`ghcr.io/noetl/server:latest` is only moved when a release or a later
`assemble-multiarch-manifest` run opts in (`MOVE_LATEST=true`). The server's `release.yml`
otherwise leaves it alone. It lagged on **3.165.5** until 2026-12-06 11:32 AM PT
(America/Los_Angeles), when assemble run 47691988956 moved it to **4.9.0** (index digest
`sha256:d032fef3f1d25afd9740aeca55f4ac3099f650a739d590387ca2cfc8b3f010ae`, checked with
`crane digest` the same day). Always pin an explicit tag, for example
`ghcr.io/noetl/server:4.10.1`, and roll production by digest.
:::

## Instance registry features (4.5.0–4.8.1)

All of these sit on the instance registry, which is mounted only with
`NOETL_INSTANCE_REGISTRY=true` (exactly `true`). The durable inbox, enrollment tokens and
push delivery each have their own switch and are off by default. The 4.8.1 trust filter has
no switch: it applies whenever the registry is mounted. See
[Interop: MCP, Agents and Instances](/docs/architecture/interop) for the registry itself.

### Durable inbox (4.5.0)

| Variable | Default | Values |
|---|---|---|
| `NOETL_INSTANCE_STORE` | `memory` | `memory` (or unset/empty): in-memory board, as before. `postgres`: durable inbox. Any other value stops the server at start-up |

With `postgres`, every task-board change is written through to `noetl.instance_tasks`
(created at start-up) and the board is rebuilt from it before the routes serve, so a restart
loses no queued task and a pre-restart claim can still complete. If the table cannot be
prepared or read, the server refuses to start.

- A submit is written as a **pending** row, then rewritten as **accepted**; only then is it
  acknowledged. If the write fails, the submitter gets **503** (retryable) and the task never
  runs anywhere.
- Retired tasks get a **tombstone** (`deleted_at`), not a delete. Each 15-second sweep
  **reconciles** rows changed by another process.
- Callback tokens are never stored: a callback due across a restart is not sent; polling
  still returns the result.
- Failed writes are retried and counted in `noetl_instance_total{outcome="store_failed"}`.

:::caution[Run one active control-plane replica with the store on]
While two processes overlap (for example during a rolling update), both can hand out the same
queued task, so it can run twice in that window. Run one replica, or drain the old pod before
the new one serves.
:::

### Enrollment tokens (4.7.0)

| Variable | Value | Requires |
|---|---|---|
| `NOETL_INSTANCE_TRUST` | `enroll` | `NOETL_INTERNAL_AUTH_MODE=enforce` **and** `NOETL_INTERNAL_API_TOKEN`; otherwise the server refuses to start |

Enrollment lets an instance become trusted without editing `NOETL_INSTANCE_TRUSTED_IDS` and
restarting. The static allowlist still applies.

| Route | Who | Does |
|---|---|---|
| `POST /api/runtime/instances/enrollments` | operator (bearer `NOETL_INTERNAL_API_TOKEN`) | mint a token: `{label, ttl_secs?, uses?}` → `{token, label, expires_ms, uses}`. Default 1 h and 1 use; `ttl_secs` is 60 s–7 days, `uses` is 1–100, at most 10,000 unused tokens. Shown once; only its SHA-256 is kept |
| `POST /api/instances/enroll` | the new instance | signed envelope, purpose `enroll`, body `{token}`. Every gate check except trust applies |
| `GET /api/runtime/instances/enrolled` | operator | list enrolled ids |
| `DELETE /api/runtime/instances/enrolled/{id}` | operator | revoke (a tombstone); drops the registration |

With `NOETL_INSTANCE_STORE=postgres`, tokens and enrolled ids persist in
`noetl.instance_enroll_tokens` and `noetl.instance_enrolled`. Without it they are kept in
memory and forgotten on restart; memory-mode replicas do not share enrollments or
revocations, and they never enable the 60-second stale-trust expiry. With the shared
PostgreSQL store, a revocation reaches other servers on their next sweep (nominally 15 s),
and a server that has not re-read the enrolled set for 60 s (`ENROLL_STALE_MS`) stops
trusting enrolled ids until it can.

### Push delivery (4.8.0)

| Variable | Default | Meaning |
|---|---|---|
| `NOETL_INSTANCE_PUSH` | off | exactly `true` turns push on |
| `NOETL_INSTANCE_PUSH_ORIGINS` | empty (none) | comma-separated `scheme://host[:port]` origins a push may reach |
| `NOETL_INSTANCE_PUSH_CONCURRENCY` | `32` | pushes in flight, server-wide, clamped to 1–1024 |

An instance that registers with `reach: push` and an `endpoint` receives a `push_token` in
its register reply (never in discovery). On a submit, the server claims the task and POSTs
`{"tasks": [<claim>]}` to the endpoint with `Authorization: Bearer <push_token>`. Push is an
accelerator: a non-2xx answer releases the claim back to the pull inbox, redirects are not
followed, a disallowed origin is never contacted, and a submit that finds no free push slot
just waits in the inbox. With push off, `push_token` is `null`.

### Untrusted peers hidden (4.8.1)

Discovery, the operator listing (`GET /api/runtime/instances`) and catalog peer lookups now
all filter through the trust gate (`gate.is_trusted`). While the enrolled set is stale,
enrolled peers are hidden and get no catalog traffic; statically trusted ids stay visible.

## Compiled rhai (4.6.0)

Compiled playbooks can now contain pure `kind: rhai` steps. This is a build-time feature of
the compiled-playbook builder (`plugins/playbook-wasm`), not of the running server:

- The rhai purity check sits behind orchestrate-core's optional `rhai-purity` Cargo feature,
  off by default. The server binary does not enable it, so it does not link rhai and compiles
  nothing to WASM. Without the feature, every `kind: rhai` step is refused for compilation.
- The check uses `noetl-rhai-pure` **0.1.1** from crates.io (published by noetl/tools v6.1.2),
  a fail-closed AST check with rhai pinned to `=1.26.1`.
- The compiled module has its own rhai limits (10,000,000 operations, 64 call levels,
  expression depths 64/32). The worker's rhai tool has none, so a very long script can succeed
  on a worker and fail when compiled.

Nothing changes for `kind: rhai` steps that workers run in a normal execution.

## Boolean flag parsing (4.9.0)

`src/env_flag.rs` adds one shared parse for **default-off operational** flags (`OffFlag`):

| Value (trimmed, case-insensitive) | Reads as |
|---|---|
| `1`, `true`, `yes`, `on` | true |
| `0`, `false`, `no`, `off` | false |
| unset, empty, anything else | false; an unrecognised value logs one warning per variable |

Only the sites that already used this rule were moved (11 sites, 12 variables), and no
resulting value changed. Examples: `NOETL_CHAIN_ADVANCE`, `NOETL_EHDB_FLOOR_EXACT`,
`NOETL_EHDB_EVENTLOG_MIRROR_ASYNC`. `NOETL_EHDB_ARCHIVE_ENABLED` and `NOETL_EHDB_PRUNE_ENABLED`
use the same words but refuse an unknown value.

:::warning[Gates keep their own parsing (4.5–4.9)]
In 4.5–4.9, trust, auth, credential, code-admission and route-exposure flags were deliberately **not**
moved. For example `NOETL_INSTANCE_REGISTRY` and `NOETL_INSTANCE_PUSH` still need exactly
`true`; `yes` or `on` leaves them off. Do not assume every `NOETL_*` boolean accepts the
shared vocabulary.

From **4.10.0** ([server#639](https://github.com/noetl/server/pull/639)), the code-admission
gates `NOETL_TOOL_KIND_MCP`, `NOETL_TOOL_KIND_AGENT` and `NOETL_CHAIN_CERT` read the shared
vocabulary and fail closed: `1`, `true`, `yes` or `on` (trimmed, any case) turns them on, and
any other value leaves them off. Other gates such as `NOETL_INSTANCE_REGISTRY` and
`NOETL_INSTANCE_PUSH` still keep their own parsing.
:::
