---
sidebar_position: 10
title: Development
description: Gateway development setup and architecture
slug: /gateway/development
---

# NoETL Gateway

Pure API gateway for NoETL - provides GraphQL and REST interfaces for playbook execution with Auth0 authentication.

## Documentation

For deployment and operations documentation, see:
- [Deployment Guide](./deployment-guide) - Building and deploying to GKE
- [Helm Reference](./helm-reference) - Helm chart configuration
- [Auth0 Setup](./auth0-setup) - Auth0 integration
- [Cloudflare Setup](./cloudflare-setup) - DNS and CDN configuration

## Architecture Principles

**Pure Gateway Design:**
- ✅ No direct database connections
- ✅ All data access through NoETL server API
- ✅ Authentication via NoETL playbooks
- ✅ Stateless request handling
- ✅ GraphQL and REST endpoints only

**What Gateway Does:**
- Exposes GraphQL API for playbook execution
- Provides REST API for Auth0 authentication (`/api/auth/*`)
- Session validation middleware
- Request routing and CORS handling
- API aggregation and orchestration

**What Gateway Does NOT Do:**
- Direct database queries
- Business logic or data processing
- Static file serving (UI served separately from `tests/fixtures/gateway_ui/`)

## Session Caching

Checked against noetl/gateway v3.22.2. The session cache is **EHDB KV**, reached through the
events writer's KV face (`NOETL_KV_ADDR`). NATS has been removed from the gateway
(`NATS-REMOVAL.md`, noetl/ai-meta#212). `NOETL_KV_ADDR` is required: the gateway does not
start without it, so there is no "cache disabled" mode any more.

### Cache Flow

1. A request carries a session token. The gateway looks it up in the `sessions` bucket
   (`src/session_cache.rs`).
2. On a hit, the cached session is used.
3. On a miss, the gateway validates the token. By default it runs the
   `auth0_validate_session` playbook (`GATEWAY_SESSION_VALIDATE_VIA_PLAYBOOK`, default on).
   With `NOETL_AUTH_SYNC=true` it calls the server's synchronous fast path,
   `POST /api/auth/session/validate`, instead.
4. The **gateway** writes the validated session into the cache (`resolve_session_cache_or_db`,
   `src/auth/mod.rs`). An invalid token is removed from the cache.
5. Login (`POST /api/auth/login`) also caches the new session.

Entries expire after `NOETL_KV_SESSION_TTL_SECS` (default 300). PostgreSQL (`auth` schema)
stays the source of truth.

:::note
The `auth0_validate_session` fixture in noetl/e2e still has a `kind: nats` step that writes
the session to NATS K/V. The gateway no longer reads that cache, so the step has no effect
on the gateway.
:::

### Configuration

```bash
# required: events writer KV and SSE faces
export NOETL_KV_ADDR=noetl-cmdbus-writer-0.noetl.svc.cluster.local:9107
export NOETL_EVENT_FEED_ADDR=noetl-cmdbus-writer-0.noetl.svc.cluster.local:9105

# optional: cache bucket and TTL (defaults shown)
export NOETL_KV_SESSION_BUCKET=sessions
export NOETL_KV_SESSION_TTL_SECS=300
```

See the [Deployment Guide](./deployment-guide#environment-variables) for every variable.

## API Endpoints

### Public Endpoints
- `GET /health` - Health check
- `POST /api/auth/login` - Authenticate with Auth0 token
- `POST /api/auth/validate` - Validate session token
- `POST /api/auth/check-access` - Check playbook access permission

### Protected Endpoints (Require Authentication)
- `POST /graphql` - Execute playbooks via GraphQL
- `GET /graphql` - GraphiQL playground
- `/noetl/{path}` - Proxy to NoETL server API (all HTTP methods)

### Real-time Callbacks (SSE)
- `GET /events` - SSE connection for real-time playbook results
- `POST /api/internal/callback/async` - Worker callback endpoint
- `POST /api/internal/progress` - Worker progress updates

All auth endpoints delegate to NoETL server playbooks.

## Architecture

Rust-based API gateway that accepts GraphQL requests from the UI and translates them into NoETL playbook executions. Features:

- **Async Callbacks**: Real-time playbook results via SSE (Server-Sent Events)
- **Session Caching**: session lookups from EHDB KV
- **Proxy Routes**: Authenticated forwarding to NoETL server API

Integrates with:
- NoETL Server (REST) — default: http://localhost:8082
- the events writer — KV face (`NOETL_KV_ADDR`, session cache and request store) and SSE face (`NOETL_EVENT_FEED_ADDR`, execution lifecycle feed)

## GraphQL Schema

**Query:**
- `health`: String — basic readiness check
- `version`: String — gateway version

**Mutation:**
- `executePlaybook(name: String!, variables: JSON, clientId: String)`: `Execution` — execute a playbook with optional async callback support
- `rerunExecution(executionId: String!, variables: JSON, clientId: String)`: `Execution` — rerun an execution with optional workload overrides

Configuration
-------------
The service is configured via environment variables:

**Server:**
- `ROUTER_PORT` (default: 8090) — HTTP server port
- `NOETL_BASE_URL` (default: http://localhost:8082) — NoETL REST API base URL

**Events writer (required):**
- `NOETL_KV_ADDR`: KV face (session cache, request store). Startup fails if empty
- `NOETL_EVENT_FEED_ADDR`: SSE face (execution lifecycle feed). Startup fails if empty
- `NOETL_KV_SESSION_BUCKET` (default `sessions`), `NOETL_KV_SESSION_TTL_SECS` (default 300), `NOETL_KV_CALLBACK_ID_PREFIX` (default `noetl.callbacks`)

The `NATS_*` variables are gone. The full list is in the [Deployment Guide](./deployment-guide#environment-variables).

## Local Development

Requirements:
- Rust toolchain (the repo pins it in `rust-toolchain.toml`)

Run:
```bash
# in a checkout of github.com/noetl/gateway
cargo run
```

Environment:
```bash
export ROUTER_PORT=8090
export NOETL_BASE_URL=http://localhost:8082
export NOETL_KV_ADDR=localhost:9107
export NOETL_EVENT_FEED_ADDR=localhost:9105
```

## Podman

Build:
```bash
podman build -t noetl/gateway:dev -f Dockerfile .   # in the gateway repo
```

Run:
```bash
podman run --rm -p 8090:8090 \
  -e NOETL_BASE_URL=http://host.docker.internal:8082 \
  -e NOETL_KV_ADDR=host.docker.internal:9107 \
  -e NOETL_EVENT_FEED_ADDR=host.docker.internal:9105 \
  noetl/gateway:dev
```

## Kind Cluster Development

See [dev-commands.md](../development/dev-commands.md) for Kind deployment commands.

## Example: Amadeus AI API Playbook

1. Ensure NoETL server is running at `http://localhost:8082` and the events writer KV/SSE faces are reachable
2. Start the gateway: `cargo run` (from crates/gateway)
3. Open GraphQL Playground at `http://localhost:8090/graphql`
4. Execute mutation:
```graphql
mutation {
  executePlaybook(
    name: "api_integration/amadeus_ai_api"
    variables: { query: "Flights from SFO to JFK tomorrow" }
    clientId: "your-sse-client-id"
  ) {
    id
    executionId
    requestId
    status
  }
}
```

**Getting Results:**
- **SSE (Real-time)**: Connect to `GET /events?session_token=xxx` to receive results via Server-Sent Events
- **Polling**: Query `GET /noetl/executions/{executionId}/status` until status is `COMPLETED` or `FAILED`

## Notes

- The gateway proxies `/noetl/*` requests to NoETL server's `/api/*` endpoints
- Canonical execution protocol through proxy:
  - Start: `POST /noetl/execute` with `{ path|catalog_id, workload, resource_kind: "playbook" }`
  - Rerun: `POST /noetl/executions/{executionId}/rerun` with `{ workload, resource_kind: "playbook" }`
  - Status: `GET /noetl/executions/{executionId}/status`
- Session caching uses EHDB KV through the events writer
- SSE callbacks enable real-time playbook result delivery to UI clients

Project Links
-------------
- Tests/fixtures playbooks: `tests/fixtures/playbooks` and `tests/fixtures/playbooks/regression_test`
- NoETL OpenAPI: http://localhost:8082/openapi.json
- tests/fixtures/playbooks/api_integration/amadeus_ai_api


### sqlx-cli

https://docs.rs/crate/sqlx-cli/0.8.2

https://dev.to/behainguyen/rust-sqlx-cli-database-migration-with-mysql-and-postgresql-42gp

- `sqlx migrate add -r my_migration_name`
- write sql scripts
- `sqlx migrate run`
- `sqlx migrate revert`
- `cargo sqlx prepare` (run always after query changing) need update cache for query! macros for all functions 
