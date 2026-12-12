# NoETL Configuration

The Rust server and worker read their settings from environment variables. Nothing is
loaded from a `.env` file. This page lists the core settings. Checked against
noetl/server v3.165.5 (`src/config/app.rs`, `src/config/database.rs`) and noetl/worker
v6.19.2 (`src/config.rs`, `src/command_bus.rs`).

:::note[Replaces the Python settings page]
An earlier version of this page described the Python `Settings` class (`noetl/config.py`,
Pydantic, `.env`, `NOETL_APP_NAME`, `NOETL_ENABLE_UI`, `POSTGRES_DB`,
`noetl server --host … --debug`). None of that applies to the Rust services.
:::

## Server

`AppConfig` is read with `envy::prefixed("NOETL_")`. Each field `foo` maps to `NOETL_FOO`.

| Variable | Default | Description |
|---|---|---|
| `NOETL_HOST` | `0.0.0.0` | Bind address |
| `NOETL_PORT` | `8082` | Port |
| `NOETL_WORKERS` | CPU count | Runtime worker threads |
| `NOETL_DEBUG` | `false` | Debug mode |
| `NOETL_SERVER_NAME` | `noetl-control-plane` | Name used for identification |
| `NOETL_SCHEMA` | `noetl` | Database schema |
| `NOETL_COMMAND_BUS` | (set `ehdb`) | Command-bus transport: `ehdb` (or `shadow`); `nats` is refused (`src/command_bus.rs`) |
| `NOETL_COMMAND_BUS_WRITER_ADDRS` | unset | Per-shard writer ingest addresses, `0@host:port,1@host:port` |
| `NOETL_POOL_ROUTES` | empty | `prefix=pool` pairs that route playbook paths to a command pool |
| `NOETL_INTERNAL_API_TOKEN` | unset | Bearer token for internal endpoints (for example, gateway push ingress). Since server 4.7.0 it is also the bearer the instance-enrollment admin routes require, and `NOETL_INSTANCE_TRUST=enroll` refuses to start without it |

`AppConfig` has many more `NOETL_*` switches for rollouts and tuning (state builder, sharding,
result storage, sweeps). Each one is documented on its field in `src/config/app.rs`.

Not every switch is an `AppConfig` field. The instance registry and its 4.5–4.8 features
(`NOETL_INSTANCE_STORE`, `NOETL_INSTANCE_TRUST=enroll`, `NOETL_INSTANCE_PUSH`, …) are read
directly in `src/instances/`, all off by default; see
[Server 4.5–4.9 Operator Notes](./server-4.5-4.9.md).

:::note[Boolean values (server 4.9.0)]
Since server 4.9.0, the default-off operational flags that already accepted
`1/true/yes/on` (and `0/false/no/off`) share one parser, `OffFlag` in `src/env_flag.rs`:
trimmed, case-insensitive, and an unrecognised value reads as off with one warning. Only those
12 variables were moved. Trust, auth, credential and route gates keep their own parsing; for
example `NOETL_INSTANCE_REGISTRY` still needs exactly `true`. The `AppConfig` fields are
unchanged.
:::

### Database

`DatabaseConfig` is read with `envy::prefixed("POSTGRES_")`:

| Variable | Default |
|---|---|
| `POSTGRES_HOST` | `localhost` |
| `POSTGRES_PORT` | `5432` |
| `POSTGRES_USER` | `noetl` |
| `POSTGRES_PASSWORD` | (required) |
| `POSTGRES_DATABASE` | `noetl` (note: not `POSTGRES_DB`) |
| `POSTGRES_MAX_CONNECTIONS` | `25`, to match pgbouncer's `default_pool_size` |
| `POSTGRES_MIN_CONNECTIONS` | `1` |
| `POSTGRES_ACQUIRE_TIMEOUT` | `30` (seconds) |

## Worker

| Variable | Default | Description |
|---|---|---|
| `NOETL_SERVER_URL` | `http://localhost:8082` | Control-plane URL |
| `WORKER_ID` | random UUID | Worker identifier |
| `WORKER_POOL_NAME` | `default` | Pool name |
| `NOETL_COMMAND_BUS` | **required** | Must be `ehdb`. `nats` is refused (the NATS bus was removed, noetl/ai-meta#212), and the worker does not start with the variable unset |
| `NOETL_COMMAND_BUS_CLAIM_ADDR` | **required** with `ehdb` | Address of the command bus claim face |
| `NOETL_FEED_FILTER_SUBJECT` | `NATS_SUBJECT` | Subject filter the pool is derived from, for example `noetl.commands.shared.>`. A worker that cannot derive its pool refuses to start |
| `WORKER_MAX_CONCURRENT` | `4` | Concurrent commands |
| `WORKER_HEARTBEAT_INTERVAL` | `15` | Heartbeat seconds |
| `WORKER_METRICS_BIND` | `0.0.0.0:$PORT`, else `:9090` | `/healthz` and `/metrics` |
| `NATS_URL` | unset | Only for opt-in readers (the subscription spool's `nats_object` backend, state-builder rehydrate). Nothing defaults to a local NATS |
| `NOETL_INTERNAL_API_TOKEN` | unset | Bearer for the server's internal API, used by the control-plane client and, when enabled, the materializer and projector loops. From v7.0.7 it is read once at startup and removed from the process environment; see [Worker secret handling](#worker-secret-handling) |
| `NOETL_INTERNAL_API_TOKEN_FILE` | unset | File holding the token. When set, readable and non-empty it wins over `NOETL_INTERNAL_API_TOKEN`. Unset or empty does nothing; a missing, unreadable or empty file logs a warning and the env value is used |
| `NOETL_SUBPROCESS_ENV_MODE` | `inherit-minus-deny` | What `shell`, `python` and claude-code `agent` children inherit (noetl-tools 6.3.0, worker v7.0.7). `allowlist` keeps only a baseline; see [Subprocess environment](/docs/reference/tools/subprocess_environment) |
| `NOETL_SUBPROCESS_ENV_PASSTHROUGH` | unset | Extra names admitted in `allowlist` mode |

### Worker secret handling

noetl/worker v7.0.6 and v7.0.7 (2026-12-11) tighten how the worker keeps secrets out of
stored errors, step subprocesses and debug output.

**Error text is scrubbed (v7.0.6,** [noetl/worker#423](https://github.com/noetl/worker/pull/423)**).**
`scrub_secrets_in_text` (`src/scrub.rs`) redacts credentials embedded in free text and
leaves the surrounding words in place. It runs on:

- a tool's provider-error summary (for example an MCP transport error) and every string in
  the result payload stored with it on `call.error`;
- a tool's error chain on `call.error` and `command.failed`, and the same error returned to
  the worker log;
- the error on `call.error` and `command.failed` when a command fails before dispatch
  (for example a malformed tool config);
- `fail` action messages emitted on `command.failed`;
- container-poll failure reasons;
- every agent tool-call result preview in `agent.tool_call` events, not only errors.

In order, it redacts:

1. every `scheme://` URL, cut to its origin: a path, query or fragment becomes `/***`, a
   URL with `@` or `%40` after `://` becomes `scheme://***`, and a URL that cannot be
   parsed becomes `<unparseable url>` (a scheme-less `user:pass@host` is not caught);
2. known secret values of at least 8 bytes: every `ctx.secrets` value, plus every
   keychain string except fields on a fixed connection-metadata list (`host`, `user`,
   `database`, `client_id`, `url` and similar), applied only where the executor has the
   step's secrets;
3. embedded patterns: `Bearer` / `Basic` credentials, `key=value` or `key: value`
   assignments whose key contains `password`, `passwd`, `pwd`, `pass`, `secret`,
   `token`, `api_key`, `access_key`, `private_key`, `credential` or `passphrase`
   (quoted, JSON and `Debug` forms included), `authorization`, `proxy-authorization`,
   `cookie`, `set-cookie` and `x-auth-token` header values, compact JWTs, common vendor
   token prefixes, and PEM or PGP private-key blocks.

Known values and embedded patterns are replaced with `[REDACTED]`, the same marker the
worker's payload scrubber uses; URLs use `***` as above.

**One read of the internal token (v7.0.7,** [noetl/worker#425](https://github.com/noetl/worker/pull/425)**).**
`NOETL_INTERNAL_API_TOKEN` used to be read in four places that disagreed about trimming
and emptiness. It is now read once in `main`, before the multi-threaded runtime starts
(`src/secrets/internal_token.rs`), and the resolved value is passed to the control-plane
client, the materializer and the projector. Nothing after startup reads it from the
environment.

- Unset, empty or whitespace-only means no token. Enabling the materializer or the
  projector without one is a startup error.
- A value that cannot be an HTTP header (an embedded newline, another control character,
  non-UTF-8 bytes) fails startup with an error instead of a panic, and the worker never
  continues unauthenticated.
- The worker removes the variable with `remove_var`. On Unix it first overwrites the
  value's bytes in the process environment with zeros, because `remove_var` alone only drops libc's pointer, and on Linux
  `/proc/<pid>/environ` would still show the original bytes. File hydration from
  `NOETL_INTERNAL_API_TOKEN_FILE` zeroes the original value before it replaces it, for
  the same reason. The variable's name can stay in that block.
- `Debug` output of the token prints `"[REDACTED]"`, and the materializer and projector
  configs redact it too (the materializer also redacts its NATS password).

v7.0.7 also pins `noetl-tools = "=6.4.0"` (from `=6.1.3`), which brings the
[subprocess environment filter](/docs/reference/tools/subprocess_environment) of 6.3.0,
on by default, and the Pub/Sub `publish` and `extend` operations of 6.4.0.

None of this is an OS isolation boundary. A same-user child can still read a secret file
such as the one `NOETL_INTERNAL_API_TOKEN_FILE` names.

## Gateway

See the [Gateway Deployment Guide](/docs/gateway/deployment-guide#environment-variables).

## Command line

The `noetl` CLI is a client. It does not configure the server process. `noetl server start`
and `noetl worker start` launch the Python-era processes; see the
[CLI architecture note](/docs/cli/architecture). Production runs the Rust `noetl-server`
and `noetl-worker` images, configured only through the variables above.

For where each variable is set across the ops playbooks and Helm values, and how to check what a running pod sees, see [Environment variables](./environment_variables.md).
