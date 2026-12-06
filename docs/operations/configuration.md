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

## Gateway

See the [Gateway Deployment Guide](/docs/gateway/deployment-guide#environment-variables).

## Command line

The `noetl` CLI is a client. It does not configure the server process. `noetl server start`
and `noetl worker start` launch the Python-era processes; see the
[CLI architecture note](/docs/cli/architecture). Production runs the Rust `noetl-server`
and `noetl-worker` images, configured only through the variables above.

For where each variable is set across the ops playbooks and Helm values, and how to check what a running pod sees, see [Environment variables](./environment_variables.md).
