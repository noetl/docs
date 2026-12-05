---
sidebar_position: 1
title: Gateway Overview
description: NoETL Gateway - API gateway for authentication and GraphQL proxy
---

# NoETL Gateway

The NoETL Gateway is a Rust-based API gateway that provides authentication, authorization, GraphQL compatibility, and authenticated REST proxy access to the NoETL platform.

Benchmark and performance results for each release are in the [gateway benchmarks](https://github.com/noetl/benchmarks/tree/main/components/gateway).

:::info[Source Code]
The gateway is its own repository, [noetl/gateway](https://github.com/noetl/gateway) (crate `noetl-gateway`; these pages were checked against v3.22.2). Its `docs/` folder covers guest sessions, auth providers, user playbook limits and scoped applications.
:::

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Browser   │────▶│  Cloudflare │────▶│   Gateway   │────▶│   NoETL     │
│             │     │   (Proxy)   │     │ (GKE/K8s)   │     │   Server    │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
       │                                    │    │                │
       │                                    ▼    │                ▼
       │                           ┌────────────┐│         ┌─────────────┐
       │                           │  EHDB KV   ││         │  PostgreSQL │
       │                           │ (sessions) ││         │   (auth)    │
       └───────────────────────────┴────────────┘│         └─────────────┘
              (Authentication)                   │
                                        ┌────────┘
                                        ▼
                               ┌─────────────┐
                               │    Auth0    │
                               │  (Identity) │
                               └─────────────┘
```

### Session Caching

The gateway caches sessions in EHDB KV, reached through the events writer's KV face
(`NOETL_KV_ADDR`, bucket `sessions`, TTL 300 s by default). NATS is no longer used
(`NATS-REMOVAL.md`; `src/session_cache.rs`):

```
Gateway Request → Check KV cache → Hit?  → Use cached session
                                 → Miss? → Validate → Gateway writes the cache
```

On a miss the gateway validates the token by running the `auth0_validate_session` playbook,
which is the default (`GATEWAY_SESSION_VALIDATE_VIA_PLAYBOOK`). With `NOETL_AUTH_SYNC=true`
it uses the server's synchronous fast path, `POST /api/auth/session/validate`, instead.
Either way the **gateway** writes the result into the cache (`resolve_session_cache_or_db`,
`src/auth/mod.rs`). PostgreSQL stays the source of truth.

## Key Features

- **Auth0 Integration**: OAuth2/OIDC authentication via Auth0 Universal Login
- **Session Caching**: Session lookups from an EHDB KV cache
- **Session Management**: Session tokens managed via NoETL playbooks (PostgreSQL source of truth)
- **GraphQL Compatibility**: Authenticated `executePlaybook` and proxy helpers for clients that prefer GraphQL
- **REST Proxy**: Canonical `/noetl/*` forwarding to NoETL server `/api/*`
- **CORS Support**: Configurable cross-origin resource sharing
- **No direct database connections**: sessions and permissions are resolved through NoETL (playbooks or the server's auth API)
- **Live updates**: SSE on `/events`, fed by the events writer (`NOETL_EVENT_FEED_ADDR`)

## Agent and MCP Execution

Gateway does not call MCP servers directly. It authenticates the client and forwards canonical execution requests to NoETL:

```http
POST /noetl/execute
{
  "path": "automation/agents/kubernetes/runtime",
  "workload": {
    "method": "tools/call",
    "tool": "pods_list_in_namespace",
    "arguments": { "namespace": "noetl" }
  },
  "resource_kind": "agent"
}
```

The NoETL server dispatches the playbook, the worker executes `kind: mcp`, and the resulting activity is tracked in NoETL execution state. This keeps GUI terminal commands, external API calls, and scheduled jobs on the same agent-as-playbook audit path.

Gateway's typed GraphQL `executePlaybook` mutation also accepts `resourceKind`; use `agent` for catalog entries registered as agent playbooks.

## API Endpoints

### Public Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/api/auth/login` | POST | Auth0 token login |
| `/api/auth/validate` | POST | Validate session |
| `/api/auth/check-access` | POST | Check playbook permissions |
| `/api/runtime/contract` | GET | Gateway route and execution contract |
| `/api/auth/logout` | POST | End a session |
| `/api/auth/providers/{provider}/{action}` | POST | Sign in through a configured auth provider (`GATEWAY_AUTH_PROVIDERS`) |
| `/api/auth/guest` | POST | Mint a guest session (only when guest sessions are configured) |
| `/noetl/api/dsl/{version,schema,tools,validate}` | GET/POST | Public DSL endpoints (only when `GATEWAY_PUBLIC_DSL` is on) |

### Protected Endpoints (Require Authentication)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/graphql` | POST | Execute playbooks via GraphQL |
| `/graphql` | GET | GraphiQL playground |
| `/noetl/{path}` | GET/POST/PUT/DELETE/PATCH | Proxy to NoETL server API |
| `/noetl/mcp`, `/noetl/mcp/{server}` | POST | MCP proxy (when `GATEWAY_MCP_PROXY` is on) |
| `/noetl/agents`, `/noetl/agents/send`, … | GET/POST | Agents proxy (when `GATEWAY_AGENTS_PROXY` is on) |

### Real-time Callbacks (SSE)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/events` | GET | SSE connection for real-time playbook results |
| `/api/internal/callback/async` | POST | Worker callback for async results |
| `/api/internal/progress` | POST | Worker progress updates |

Also served: `/metrics`, `/ingress/{listener}` (push ingress, needs `NOETL_INTERNAL_API_TOKEN`)
and `/sharding/preview` (`src/main.rs`).

## Documentation

| Guide | Description |
|-------|-------------|
| [Deployment Guide](./deployment-guide) | Building, deploying to GKE, static IP setup |
| [Helm Reference](./helm-reference) | Complete Helm chart configuration |
| [Auth0 Setup](./auth0-setup) | Auth0 application and integration |
| [Auth Integration](./auth-integration) | Auth playbooks and session management |
| [Async Callbacks](./async-callbacks) | SSE/WebSocket real-time playbook results |
| [Cloudflare Setup](./cloudflare-setup) | DNS, SSL, caching configuration |
| [API Usage Guide](./api-usage) | How to authenticate and call playbooks |

## Quick Start

### Deploy to GKE

```bash
noetl run automation/iap/gcp/deploy_gke_stack.yaml \
  --set project_id=YOUR_PROJECT_ID \
  --set deploy_gateway=true \
  --set create_cluster=false \
  --set deploy_noetl=false
```

### Local Development

```bash
# In a checkout of github.com/noetl/gateway
export ROUTER_PORT=8090
export NOETL_BASE_URL=http://localhost:8082
export CORS_ALLOWED_ORIGINS=http://localhost:3000
# required: the events writer's KV and SSE faces (startup fails if empty)
export NOETL_KV_ADDR=localhost:9107
export NOETL_EVENT_FEED_ADDR=localhost:9105
cargo run
```

### Test with Port Forward

```bash
# Port forward to deployed gateway
kubectl port-forward -n gateway svc/gateway 8091:80

# Test health
curl http://localhost:8091/health
```

## Related Resources

- **Source Code**: [noetl/gateway](https://github.com/noetl/gateway)
- **Helm Chart**: [`automation/helm/gateway/` in noetl/ops](https://github.com/noetl/ops/tree/main/automation/helm/gateway) (lags the gateway; see the [Deployment Guide](./deployment-guide#helm-chart-configuration))
- **UI Fixtures**: [`fixtures/gateway_ui/` in noetl/e2e](https://github.com/noetl/e2e/tree/main/fixtures/gateway_ui)
- **Auth Playbooks**: [`fixtures/playbooks/api_integration/auth0/` in noetl/e2e](https://github.com/noetl/e2e/tree/main/fixtures/playbooks/api_integration/auth0)
