# NoETL Kubernetes Environment Variables Checklist

This document lists all required environment variables for NoETL components to function correctly in a Kubernetes cluster.

## Component Connectivity Matrix

Values are taken from the noetl/ops prod manifests at `7695b1b` (`ci/manifests/noetl/*-prod.yaml`).
The command bus is the EHDB writer StatefulSet `noetl-cmdbus-writer` (`cmdbus-writer-statefulset-prod.yaml`).

| From → To | Address | Required for |
|-----------|---------|--------------|
| Gateway → NoETL server | `http://noetl.noetl.svc.cluster.local:8082` (`NOETL_BASE_URL`) | Auth playbook execution, API proxy |
| Gateway → writer KV face | `noetl-cmdbus-writer-0.noetl.svc.cluster.local:9107` (`NOETL_KV_ADDR`) | Session cache, request store |
| Gateway → writer SSE face | `noetl-cmdbus-writer-0.noetl.svc.cluster.local:9105` (`NOETL_EVENT_FEED_ADDR`) | Execution lifecycle feed |
| Server → writer ingest | `0@noetl-cmdbus-writer-0.noetl.svc.cluster.local:9100` (`NOETL_COMMAND_BUS_WRITER_ADDRS`) | Command publishing |
| Worker → writer claim | `noetl-cmdbus-writer-0.noetl.svc.cluster.local:9101` (`NOETL_COMMAND_BUS_CLAIM_ADDR`) | Command claiming |
| Worker → NoETL server | `http://noetl.noetl.svc.cluster.local:8082` (`NOETL_SERVER_URL`) | Events, credentials, catalog |
| Server → Postgres | `pgbouncer.postgres.svc.cluster.local` (`POSTGRES_HOST`) | Event storage, catalog |
| Worker → Postgres | Via credentials API | Playbook data operations |

NATS is no longer on any of these paths. The worker refuses `NOETL_COMMAND_BUS=nats`, and
gateway v3.22 has no NATS client. Playbooks can still use NATS through the `nats` tool kind.

---

## 1. NoETL Server (`noetl-server`)

### Required Environment Variables

```yaml
NOETL_HOST: "0.0.0.0"
NOETL_PORT: "8082"

# PostgreSQL (envy POSTGRES_ prefix; src/config/database.rs)
POSTGRES_HOST: "pgbouncer.postgres.svc.cluster.local"
POSTGRES_PORT: "5432"
POSTGRES_USER: "noetl"
POSTGRES_PASSWORD: "<from secret>"
POSTGRES_DATABASE: "noetl"
NOETL_SCHEMA: "noetl"

# Command bus (src/command_bus.rs): ehdb, or shadow; nats is refused
NOETL_COMMAND_BUS: "ehdb"
NOETL_COMMAND_BUS_WRITER_ADDRS: "0@noetl-cmdbus-writer-0.noetl.svc.cluster.local:9100"

# Shared with the gateway for internal routes
NOETL_INTERNAL_API_TOKEN: "<from secret>"
```

See [Configuration](/docs/operations/configuration) for every server variable and its default.

---

## 2. NoETL Worker (`noetl-worker`)

### Required Environment Variables

```yaml
NOETL_SERVER_URL: "http://noetl.noetl.svc.cluster.local:8082"
WORKER_POOL_NAME: "default"

# Command bus: both required; the worker does not start without them
NOETL_COMMAND_BUS: "ehdb"
NOETL_COMMAND_BUS_CLAIM_ADDR: "noetl-cmdbus-writer-0.noetl.svc.cluster.local:9101"
NOETL_FEED_FILTER_SUBJECT: "noetl.commands.shared.>"

# Optional
WORKER_MAX_CONCURRENT: "4"
WORKER_HEARTBEAT_INTERVAL: "15"
WORKER_METRICS_BIND: "0.0.0.0:9090"
```

The prod manifest (`worker-rust-deployment-prod.yaml`) also sets the `NOETL_EHDB_*` tier variables.

### Note: Worker does NOT need direct Postgres access - it uses Server API for credentials

---

## 3. Gateway (`gateway`)

### Required Environment Variables

```yaml
ROUTER_PORT: "8090"
RUST_LOG: "info,gateway=debug"

# NoETL server connection
NOETL_BASE_URL: "http://noetl.noetl.svc.cluster.local:8082"

# EHDB (both required since v3.22; NATS was removed)
NOETL_KV_ADDR: "noetl-cmdbus-writer-0.noetl.svc.cluster.local:9107"
NOETL_EVENT_FEED_ADDR: "noetl-cmdbus-writer-0.noetl.svc.cluster.local:9105"

# Auth playbooks
AUTH_PLAYBOOK_LOGIN: "api_integration/auth0/auth0_login"
AUTH_PLAYBOOK_VALIDATE_SESSION: "api_integration/auth0/auth0_validate_session"
AUTH_PLAYBOOK_CHECK_ACCESS: "api_integration/auth0/check_playbook_access"
AUTH_PLAYBOOK_TIMEOUT_SECS: "60"

# CORS
CORS_ALLOWED_ORIGINS: "http://localhost:8080,http://localhost:8090,http://localhost:3000"
```

See the [gateway deployment guide](/docs/gateway/deployment-guide) for the full list.

---

## 4. Required Kubernetes Resources

### Namespaces
- `noetl` - Server and workers
- `gateway` - Gateway service
- `nats` - NATS JetStream (only for the `nats` tool kind and the e2e auth fixtures)
- `postgres` - PostgreSQL

### Services
```yaml
# NoETL Server Service
apiVersion: v1
kind: Service
metadata:
  name: noetl
  namespace: noetl
spec:
  ports:
  - port: 8082
    targetPort: 8082
  selector:
    app: noetl-server

# Gateway Service
apiVersion: v1
kind: Service
metadata:
  name: gateway
  namespace: gateway
spec:
  ports:
  - port: 8090
    targetPort: 8090
  selector:
    app: gateway
```

### Secrets
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: noetl-secret
  namespace: noetl
type: Opaque
data:
  POSTGRES_PASSWORD: <base64-encoded>
  NOETL_PASSWORD: <base64-encoded>
```

---

## 5. Credential Registration

The following credentials must be registered in the NoETL catalog for auth playbooks:

Write each credential as JSON and register it with `noetl register credential -f`. This is how
`automation/gcp_gke/noetl_gke_fresh_stack.yaml` does it.

### PostgreSQL Credential (`pg_auth`)
```bash
cat > pg_auth.json <<'JSON'
{
  "name": "pg_auth",
  "type": "postgres",
  "data": {
    "db_host": "postgres.postgres.svc.cluster.local",
    "db_port": "5432",
    "db_user": "noetl",
    "db_password": "<password>",
    "db_name": "noetl"
  }
}
JSON
noetl register credential -f pg_auth.json
```

### NATS Credential (`nats_credential`)

The e2e auth0 fixtures still write sessions to NATS KV and need this credential. The gateway
itself no longer reads NATS. Whether the fixtures should move to EHDB KV is an open owner decision.

```bash
cat > nats_credential.json <<'JSON'
{
  "name": "nats_credential",
  "type": "nats",
  "data": {
    "nats_url": "nats://nats.nats.svc.cluster.local:4222",
    "nats_user": "<user>",
    "nats_password": "<password>"
  }
}
JSON
noetl register credential -f nats_credential.json
```

---

## 6. Auth Playbook Registration

All auth playbooks must be registered in the catalog:

```bash
# from a checkout of noetl/e2e
noetl catalog register fixtures/playbooks/api_integration/auth0/auth0_login.yaml
noetl catalog register fixtures/playbooks/api_integration/auth0/auth0_validate_session.yaml
noetl catalog register fixtures/playbooks/api_integration/auth0/check_playbook_access.yaml
```

---

## 7. Verification Commands

### Check Connectivity
```bash
# Gateway → Server
kubectl exec -n gateway deployment/gateway -- wget -q -O- http://noetl.noetl.svc.cluster.local:8082/api/health

# Worker → Server
kubectl exec -n noetl deployment/noetl-worker -- curl -s http://noetl.noetl.svc.cluster.local:8082/api/health

# Worker → Gateway
kubectl exec -n noetl deployment/noetl-worker -- curl -s http://gateway.gateway.svc.cluster.local:8090/health
```

### Check the command bus
```bash
kubectl -n noetl get statefulset noetl-cmdbus-writer
# prod manifest name is noetl-worker-rust; the Helm chart uses noetl-worker
kubectl -n noetl logs deploy/noetl-worker-rust --tail=200 | grep -i -E "command.bus|claim"
```

### Check Credentials
```bash
noetl catalog list Credential
```

### Check Auth Playbooks
```bash
noetl catalog list Playbook | grep auth0
```

---

## 8. Common Issues

### "Callback for unknown request_id"
**Cause**: Playbook executed via CLI, not through Gateway UI
**Resolution**: This is expected. Callbacks only work when execution is initiated through the Gateway UI.

### "Postgres connection is not configured"
**Cause**: Missing `pg_auth` credential or workload variable not resolved
**Resolution**:
1. Register `pg_auth` credential
2. Ensure playbook uses `auth: "{{ workload.pg_auth }}"` (not circular reference)

### "You do not have permission to execute this playbook"
**Cause**: Auth playbooks not registered or permission check failing
**Resolution**:
1. Register all auth0 playbooks
2. Check `auth.playbook_permissions` table has correct entries
3. Verify user has active session in `auth.sessions`

### Gateway not receiving auth callbacks
**Cause**: Playbooks using wrong `gateway_url`
**Resolution**: Ensure `gateway_url: "http://gateway.gateway.svc.cluster.local:8090"` in playbook workload
