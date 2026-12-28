# NoETL Rust Worker Pool

:::caution[Earlier worker pool design]
The sections from [Earlier worker pool design](#earlier-worker-pool-design) to the end of the
page describe the NATS-era `worker-pool` crate: a Rust worker that received commands from the
control plane over NATS JetStream and reported events and heartbeats over HTTP, written while the
Python-era platform was still in place. That Python platform was removed in noetl/noetl
`25bef859` (2026-08-30). The current worker no longer takes commands from NATS, and the
`crates/worker-pool` build paths and Python server image steps below do not apply to it.
[Worker pool on the Rust platform](#worker-pool-on-the-rust-platform) describes how the current
`noetl-worker` binary registers, claims commands from the EHDB command bus, runs tools, and
shuts down.
:::

## Worker pool on the Rust platform

Checked on 2026-12-28 against noetl/worker v7.1.1 (`a46e2fe8`; `main` `d9e5e1a` adds only a
`src/sharding.rs` comment change), noetl/server v4.11.8 (`29903707`), noetl/tools v6.7.0
(`8e1fbe8b`), and noetl/ops `main` (`34ebcae0`). File paths below are in noetl/worker unless
another repository is named. For the transports between the server and workers, see [NoETL
Worker Communication Architecture](./noetl_worker_communication.md). For the core worker
variables, see [Configuration](/docs/operations/configuration).

The current worker is the `noetl-worker` binary built from the `noetl-worker` crate
(`Cargo.toml`, `src/main.rs`; the container image starts it with `ENTRYPOINT
["./noetl-worker"]`). It is a pull worker: it takes command notifications from the EHDB command
bus, claims each command from the server over HTTP, executes it through its tool registry, WASM
plug-in host, or hosted agent loop, and reports events back to the server over HTTP. NATS is not
used for command delivery.

### Command delivery and claiming

- **EHDB command bus only.** In command mode, `NOETL_COMMAND_BUS` is required and has no
  default. The worker consumes commands only when it is `ehdb`. `nats` is refused because that
  transport was removed, an unset or unknown value stops startup, and `shadow` is accepted by
  the parser but refused by the worker because the worker consumes from EHDB only in pure `ehdb`
  mode (`src/command_bus.rs`, `src/worker.rs`). With `ehdb`, `NOETL_COMMAND_BUS_CLAIM_ADDR` is
  required; it names the claim coordinator, for example
  `noetl-cmdbus-writer-0.noetl.svc.cluster.local:9101` in the prod user-pool manifest (noetl/ops
  `ci/manifests/noetl/worker-rust-deployment-prod.yaml`).
- **Pool routing.** The worker derives its pool from `NOETL_FEED_FILTER_SUBJECT`, falling back
  to `NATS_SUBJECT` (default `noetl.commands`), and subscribes to `commands.<pool>.>`
  (`src/config.rs`, `src/worker.rs`). If no pool can be derived, the worker refuses to start
  rather than defaulting to `shared`. In prod, the user pool sets
  `NOETL_FEED_FILTER_SUBJECT=noetl.commands.shared.>` and the system pool sets
  `noetl.commands.system.>` (noetl/ops prod manifests).
- **Claim.** The coordinator hands the worker a notification. The worker then calls `POST
  /api/commands/{event_id}/claim` on the server named in the notification, and a successful
  claim response carries the full command (`src/command_bus.rs`, `src/dispatch.rs`,
  `src/client/control_plane.rs`; noetl/server `src/main.rs`). The claim is the execution
  commitment: after a successful claim the worker acknowledges the bus record and runs the
  command off the pull loop (`src/worker.rs`).
- **Server side.** The server publishes command notifications to the EHDB command bus when its
  own `NOETL_COMMAND_BUS` is `ehdb`. `shadow` is still accepted and publishes to EHDB, but an
  EHDB publish failure is only logged in `shadow`, and the server logs an error for the NATS
  half, which no longer exists (noetl/server `src/handlers/execute.rs`). That variable is
  required on the server too, and `nats` is refused (noetl/server `src/command_bus.rs`). The
  server's event transport is selected separately by `NOETL_EVENT_BUS`, which is also required
  and refuses `nats` (noetl/server `src/event_bus.rs`).

### Registration, heartbeat, and concurrency

- **Registration.** At startup the worker registers with `POST /api/worker/pool/register`. A
  failed registration is logged and the worker keeps running (`src/worker.rs`). It sends `POST
  /api/worker/pool/heartbeat` every `WORKER_HEARTBEAT_INTERVAL` seconds (default `15`,
  `src/config.rs`). If the server answers a heartbeat with 404, meaning the worker is not
  registered, the worker registers again: at once on the first such 404, then at most once every
  four heartbeats while the server keeps answering 404 (`REREGISTER_EVERY_BEATS`)
  (`src/worker.rs`, `src/client/control_plane.rs`; noetl/server `src/services/runtime.rs`). On
  shutdown it calls `DELETE /api/worker/pool/deregister`. The server lists pools at `GET
  /api/worker/pools` (noetl/server `src/main.rs`).
- **Concurrency.** A semaphore limits in-flight commands to `WORKER_MAX_CONCURRENT` (default
  `4`). The pull loop waits for a free slot before it takes the next command, and each command
  claimed through the pull loop runs in its own task that holds the slot until it finishes; with
  local drive, later commands in the same chain run inside that task and keep the same slot
  (`src/worker.rs`).
- **Identity.** `WORKER_ID` defaults to a random UUID, `WORKER_POOL_NAME` defaults to `default`,
  and `NOETL_SERVER_URL` defaults to `http://localhost:8082` (`src/config.rs`). The prod user
  pool sets `WORKER_POOL_NAME=worker-rust-pool` and takes `WORKER_ID` from the pod name
  (noetl/ops `ci/manifests/noetl/worker-rust-deployment-prod.yaml`).
- **Health and metrics.** The worker serves `/healthz`, `/readyz`, and `/metrics` on
  `WORKER_METRICS_BIND`, otherwise `0.0.0.0:$PORT` when `PORT` is set, otherwise `0.0.0.0:9090`
  (`src/config.rs`, `src/metrics_server.rs`).

### Tool execution

The worker builds its tool registry from `noetl-tools` `create_default_registry` and adds its
own `mcp` implementation, which replaces the `noetl-tools` `mcp` tool
(`src/executor/command.rs`; noetl/tools `src/registry.rs`). The worker pins `noetl-tools =
"=6.6.0"` (`Cargo.toml`). That release registers `shell`, `rhai`, `http`, `duckdb`, `ducklake`,
`postgres`, `python`, `snowflake`, `transfer`, `script`, `playbook`, `provider`, `noop`,
`task_sequence`, `result_fetch`, `artifact`, `container`, `nats`, `mcp`, and `subscription`
(noetl/tools v6.6.0 `src/tools/mod.rs`). `kind: object_store`, added in noetl/tools v6.7.0, is
not in the v6.6.0 registry, and it is a [local CLI runtime](/docs/reference/tools/object_store)
kind. `kind: agent` is registered only when `NOETL_WORKER_AGENT_TOOL` is exactly `true`; the
prod user pool sets it. The opt-in hosted agent loop, used for `kind: agent` steps with
playbook-bound tools only when `NOETL_WORKER_AGENT_TOOL` and `NOETL_WORKER_AGENT_PLAYBOOK_TOOLS`
are both exactly `true`, runs outside the registry (`src/executor/command.rs`,
`src/executor/agent_host.rs`). `kind: wasm` does not go through the registry either: the worker
routes it to its WASM plug-in host, which is compiled in by default (`src/executor/command.rs`,
`Cargo.toml`).

Local drive is optional. With `NOETL_WORKER_LOCAL_DRIVE=true` (default off) on the worker and
`NOETL_SERVER_ADVANCE_API=true` (default off; noetl/server `src/config/app.rs`) on the server, a
worker can drive the next step itself after a command ends with `command.completed`, instead of
leaving that drive to the system pool. A parked step (`pending_callback`) and the
`__orchestrate__` step are excluded, and a tool result with status `Error` or `Timeout` ends as
`command.failed` only when `NOETL_EXECUTION_FAIL_ON_STEP_ERROR` is on
(`src/executor/command.rs`; the prod user pool sets it). The server also falls back to the
normal drive unless its off-server state-builder topology and publish settings allow it
(noetl/server `src/handlers/advance.rs`). Before running a command, the worker checks that at
least `NOETL_LOCAL_DRIVE_MIN_FREE_SLOTS` other slots are free (default `1`); if not, the command
takes the normal path (`src/worker.rs`, `src/local_drive.rs`). For an eligible completion, the
worker requests the drive input from the server (`POST /api/executions/{execution_id}/advance`,
phase `begin`), builds the drive state, runs `system/orchestrate` in its own WASM host, and
sends the result back for the server to apply (`src/executor/command.rs`). When applying it, the
server normally claims the first next command on this worker's pool subject for this worker and
returns it, and the worker runs it on the same slot; against a server without that handoff, the
worker claims a same-pool next command itself (`src/executor/command.rs`). Chaining onto the
same slot needs `NOETL_FEED_FILTER_SUBJECT` set explicitly, because local drive reads only that
variable and does not fall back to `NATS_SUBJECT` (`src/local_drive.rs`). If the server does not
serve the advance API, the worker turns local drive off for the rest of the process
(`src/local_drive.rs`). The prod user pool sets `NOETL_WORKER_LOCAL_DRIVE=true`.

### Sharding and shutdown

- **Shard settings.** At startup the worker validates `NOETL_SHARD_COUNT` (default `1`) and
  `NOETL_SHARD_INDEX` (default `0`). `NOETL_SHARD_COUNT` must be a positive divisor of 4096, and
  the index must be smaller than the count (`src/main.rs`, `src/sharding.rs`). These settings
  change EHDB event-log shard ownership only when `NOETL_EHDB_EVENTLOG_BACKEND=durable_segment`
  is selected; the default backend is `local_reference`.
- **No affinity steering.** The worker's `AffinityConfig` is runtime-inert: nothing outside
  tests reads it, so setting `NOETL_STATE_AFFINITY_ROUTE` does not steer commands
  (`src/sharding.rs`). noetl/ops `676f928b` removed that variable from the prod system-pool
  manifests, and the prod manifests no longer set it.
- **Drain.** On SIGTERM or SIGINT the worker stops claiming, waits for in-flight commands up to
  `NOETL_WORKER_DRAIN_TIMEOUT_SECS` (default 150 seconds, or 20 seconds on a process that hosts
  a bus writer), deregisters, and then seals any EHDB writer it hosts within
  `NOETL_EHDB_SHUTDOWN_TIMEOUT_MS` (default 15000) (`src/main.rs`, `src/worker.rs`).
- **Other mode.** `WORKER_MODE=subscription` runs the same binary as the continuous subscription
  runtime instead of the command-pull pool (`src/main.rs`). That mode starts before the command-bus
  setup, so the `NOETL_COMMAND_BUS` requirement above applies to command mode.

## Earlier worker pool design

Every section from here to the end of the page is the original worker pool page. It describes
the NATS-era `worker-pool` crate, a Rust worker that ran alongside the Python-era control plane.
That Python platform was removed in noetl/noetl `25bef859` (2026-08-30); the legacy crates
workspace that held `worker-pool` had been removed earlier, in noetl/noetl `f8e380b8`
(2026-03-03). The page also carries a "NATS-era page" note added later.

# NoETL Rust Worker Pool

The Rust Worker Pool is a high-performance worker implementation that executes workflow commands received from the NoETL control plane via NATS messaging.

Benchmark and performance results for each release are in the [worker benchmarks](https://github.com/noetl/benchmarks/tree/main/components/worker).

## Overview

### Architecture

```
┌─────────────────┐     ┌─────────────┐     ┌──────────────────┐
│  NoETL Server   │────▶│    NATS     │────▶│  Rust Worker     │
│  (Control Plane)│     │  JetStream  │     │  Pool            │
└─────────────────┘     └─────────────┘     └──────────────────┘
        │                                            │
        │◀───────── HTTP Events/Heartbeats ─────────│
        └────────────────────────────────────────────┘
```

:::caution[NATS-era page]
This page describes the `worker-pool` crate from the NATS era. The current worker is
[noetl/worker](https://github.com/noetl/worker) (v7.0.7; the details below were checked at v6.19.2). It claims commands from the EHDB command bus,
not NATS: `NOETL_COMMAND_BUS=ehdb` and `NOETL_COMMAND_BUS_CLAIM_ADDR` are required, and `nats` is
refused (noetl/ai-meta#212). `NATS_URL`/`NATS_STREAM`/`NATS_CONSUMER` are read only for opt-in
playbook features, not for command delivery. For current variables see
[Configuration](/docs/operations/configuration). The NATS setup steps below are historical.
:::

### Components

| Component | Description |
|-----------|-------------|
| `noetl-tools` | Shared tool library with implementations for shell, HTTP, Rhai, DuckDB, PostgreSQL, Python, Snowflake, Transfer, and Script tools |
| `worker-pool` | Worker binary that subscribes to NATS and executes commands |

### Supported Tools

| Tool | Description |
|------|-------------|
| `shell` | Execute shell commands |
| `http` | Make HTTP requests with authentication |
| `rhai` | Execute Rhai scripts |
| `duckdb` | Query DuckDB databases |
| `postgres` | Query PostgreSQL databases |
| `python` | Execute Python scripts |
| `snowflake` | Execute Snowflake SQL queries |
| `transfer` | Transfer data between databases |
| `script` | Execute scripts as Kubernetes jobs |

---

## Local Development

### Prerequisites

- Rust 1.75+ (install via [rustup](https://rustup.rs/))
- Podman (for containerized dependencies)
- NATS Server (for message queue)

### Building from Source

```bash
# Clone the repository
git clone https://github.com/noetl/noetl.git
cd noetl

# Build in debug mode
cargo build -p worker-pool

# Build in release mode (optimized)
cargo build --release -p worker-pool

# Run tests
cargo test -p noetl-tools
cargo test -p worker-pool
```

### Running Locally

#### 1. Start Dependencies

```bash
# Start NATS with JetStream
podman run -d --name nats \
  -p 4222:4222 \
  -p 8222:8222 \
  nats:latest -js

# Start PostgreSQL (optional, for postgres tool)
podman run -d --name postgres \
  -e POSTGRES_PASSWORD=demo \
  -e POSTGRES_USER=noetl \
  -e POSTGRES_DB=noetl \
  -p 5432:5432 \
  postgres:15
```

#### 2. Configure Environment

Create a `.env` file:

```bash
# Worker Configuration
WORKER_ID=local-worker-1
WORKER_POOL_NAME=local-pool
NOETL_SERVER_URL=http://localhost:8082
NATS_URL=nats://localhost:4222
NATS_STREAM=NOETL_COMMANDS
NATS_CONSUMER=worker-pool
WORKER_HEARTBEAT_INTERVAL=15
WORKER_MAX_CONCURRENT=4

# Logging
RUST_LOG=info,worker_pool=debug,noetl_tools=debug
```

#### 3. Run the Worker

```bash
# Using cargo
cargo run -p worker-pool

# Or run the release binary directly
./target/release/noetl-worker
```

### Development Workflow

```bash
# Watch for changes and rebuild
cargo watch -x 'build -p worker-pool'

# Run with specific log level
RUST_LOG=debug cargo run -p worker-pool

# Run clippy for linting
cargo clippy -p noetl-tools -p worker-pool

# Format code
cargo fmt --all
```

---

## Kind Cluster Deployment

### Prerequisites

- [kind](https://kind.sigs.k8s.io/) installed
- [kubectl](https://kubernetes.io/docs/tasks/tools/) configured
- [helm](https://helm.sh/docs/intro/install/) v3+
- Podman running

### Setup Kind Cluster

```bash
# Create kind cluster with ingress support
cat <<EOF | kind create cluster --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  kubeadmConfigPatches:
  - |
    kind: InitConfiguration
    nodeRegistration:
      kubeletExtraArgs:
        node-labels: "ingress-ready=true"
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
    protocol: TCP
  - containerPort: 443
    hostPort: 443
    protocol: TCP
- role: worker
- role: worker
EOF

# Verify cluster
kubectl cluster-info
```

### Build and Load Images

```bash
# Build the worker-pool image
podman build -f crates/worker-pool/Dockerfile -t noetl-worker-pool:latest .

# Load into kind cluster
kind load docker-image noetl-worker-pool:latest

# Build and load NoETL server image (if needed)
podman build -f docker/noetl/pip/Dockerfile -t noetl:latest .
kind load docker-image noetl:latest
```

### Deploy Infrastructure

```bash
# Deploy NATS
helm repo add nats https://nats-io.github.io/k8s/helm/charts/
helm install nats nats/nats \
  --namespace nats \
  --create-namespace \
  --set nats.jetstream.enabled=true

# Deploy PostgreSQL
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install postgres bitnami/postgresql \
  --namespace postgres \
  --create-namespace \
  --set auth.postgresPassword=demo \
  --set auth.database=noetl
```

### Deploy NoETL Stack

#### Using Helm Directly

```bash
# Deploy with local images
helm upgrade --install noetl automation/helm/noetl \
  --namespace noetl \
  --create-namespace \
  --set image.repository=noetl \
  --set image.tag=latest \
  --set image.pullPolicy=Never \
  --set workerPool.enabled=true \
  --set workerPool.image.repository=noetl-worker-pool \
  --set workerPool.image.tag=latest \
  --set workerPool.image.pullPolicy=Never
```

#### Using Playbook

```bash
# Deploy full stack
noetl run automation/deployment/noetl-stack.yaml \
  --set action=deploy \
  --set registry='' \
  --set namespace=noetl
```

### Verify Deployment

```bash
# Check pods
kubectl get pods -n noetl

# Check logs
kubectl logs -n noetl -l app=noetl-worker-pool --tail=50

# Port forward to access server
kubectl port-forward -n noetl svc/noetl 8082:8082
```

### Cleanup

```bash
# Remove NoETL
helm uninstall noetl -n noetl

# Delete kind cluster
kind delete cluster
```

---

## GKE (Google Kubernetes Engine) Deployment

### Prerequisites

- Google Cloud account with billing enabled
- [gcloud CLI](https://cloud.google.com/sdk/docs/install) installed and configured
- GKE cluster created
- Artifact Registry repository for images

### Setup GCP Resources

```bash
# Set project
export PROJECT_ID=your-project-id
export REGION=us-central1
export CLUSTER_NAME=noetl-cluster

gcloud config set project $PROJECT_ID

# Create Artifact Registry repository
gcloud artifacts repositories create noetl \
  --repository-format=podman \
  --location=$REGION \
  --description="NoETL container images"

# Configure Podman authentication
gcloud auth configure-docker ${REGION}-docker.pkg.dev

# Create GKE Autopilot cluster (recommended)
gcloud container clusters create-auto $CLUSTER_NAME \
  --region=$REGION \
  --project=$PROJECT_ID

# Or create Standard cluster
gcloud container clusters create $CLUSTER_NAME \
  --region=$REGION \
  --num-nodes=3 \
  --machine-type=e2-standard-4 \
  --enable-autoscaling \
  --min-nodes=1 \
  --max-nodes=10
```

### Build and Push Images

```bash
# Set registry
export REGISTRY=${REGION}-docker.pkg.dev/${PROJECT_ID}/noetl

# Build worker-pool
podman build -f crates/worker-pool/Dockerfile \
  -t ${REGISTRY}/noetl-worker-pool:latest \
  -t ${REGISTRY}/noetl-worker-pool:$(git rev-parse --short HEAD) \
  .

# Push to Artifact Registry
podman push ${REGISTRY}/noetl-worker-pool:latest
podman push ${REGISTRY}/noetl-worker-pool:$(git rev-parse --short HEAD)

# Build and push NoETL server
podman build -f docker/noetl/pip/Dockerfile \
  -t ${REGISTRY}/noetl:latest \
  .
podman push ${REGISTRY}/noetl:latest
```

#### Using Playbook for Build/Push

```bash
noetl run automation/deployment/worker-pool.yaml \
  --set action=all \
  --set registry=${REGISTRY}
```

### Deploy to GKE

#### Configure kubectl

```bash
gcloud container clusters get-credentials $CLUSTER_NAME \
  --region=$REGION \
  --project=$PROJECT_ID
```

#### Deploy Infrastructure

```bash
# Deploy NATS with JetStream
helm repo add nats https://nats-io.github.io/k8s/helm/charts/
helm install nats nats/nats \
  --namespace nats \
  --create-namespace \
  --set nats.jetstream.enabled=true \
  --set nats.jetstream.fileStore.pvc.size=10Gi

# Deploy Cloud SQL Proxy or managed PostgreSQL
# Option 1: Cloud SQL with proxy
# Option 2: Self-managed PostgreSQL
helm install postgres bitnami/postgresql \
  --namespace postgres \
  --create-namespace \
  --set auth.postgresPassword=your-secure-password \
  --set auth.database=noetl \
  --set primary.persistence.size=50Gi \
  --set primary.resources.requests.memory=1Gi \
  --set primary.resources.requests.cpu=500m
```

#### Deploy NoETL Stack

```bash
# Create values override file
cat > gke-values.yaml <<EOF
namespace: noetl

image:
  repository: ${REGISTRY}/noetl
  tag: latest
  pullPolicy: Always

workerPool:
  enabled: true
  poolName: worker-rust-pool
  replicas: 3
  image:
    repository: ${REGISTRY}/noetl-worker-pool
    tag: latest
    pullPolicy: Always
  resources:
    requests:
      cpu: "250m"
      memory: "512Mi"
    limits:
      cpu: "2"
      memory: "2Gi"

worker:
  replicas: 2
  resources:
    requests:
      cpu: "250m"
      memory: "512Mi"
    limits:
      cpu: "1"
      memory: "1Gi"

persistence:
  data:
    enabled: true
    storageClassName: standard-rwx
    size: 50Gi
  logs:
    enabled: true
    storageClassName: standard
    size: 20Gi

ingress:
  enabled: true
  className: gce
  host: noetl.your-domain.com
  tls:
    enabled: true
  managedCertificate:
    enabled: true
    name: noetl-cert

config:
  workerPool:
    RUST_LOG: "info,worker_pool=info,noetl_tools=info"
    WORKER_POOL_NAME: "gke-rust-pool"
    WORKER_MAX_CONCURRENT: "8"
EOF

# Deploy
helm upgrade --install noetl automation/helm/noetl \
  --namespace noetl \
  --create-namespace \
  -f gke-values.yaml \
  --wait \
  --timeout 10m
```

#### Using Playbook

```bash
noetl run automation/deployment/noetl-stack.yaml \
  --set action=deploy \
  --set registry=${REGISTRY} \
  --set namespace=noetl
```

### Production Considerations

#### Resource Sizing

| Component | CPU Request | Memory Request | CPU Limit | Memory Limit |
|-----------|-------------|----------------|-----------|--------------|
| Server | 500m | 1Gi | 2 | 4Gi |
| Python Worker | 250m | 512Mi | 1 | 2Gi |
| Rust Worker Pool | 250m | 512Mi | 2 | 2Gi |

#### Autoscaling

```yaml
# Add HPA for worker-pool
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: noetl-worker-pool-hpa
  namespace: noetl
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: noetl-worker-pool
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

#### Monitoring

```bash
# Deploy Prometheus/Grafana for monitoring
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace
```

### Troubleshooting

#### Check Pod Status

```bash
kubectl get pods -n noetl -o wide
kubectl describe pod -n noetl <pod-name>
```

#### View Logs

```bash
# Worker pool logs
kubectl logs -n noetl -l app=noetl-worker-pool --tail=100 -f

# All components
kubectl logs -n noetl -l app=noetl-server --tail=50
kubectl logs -n noetl -l app=noetl-worker --tail=50
```

#### Debug Connectivity

```bash
# Test NATS connection
kubectl run nats-test --rm -it --restart=Never \
  --image=natsio/nats-box:latest \
  -- nats sub -s nats://nats.nats.svc.cluster.local:4222 ">"

# Test server connectivity
kubectl run curl-test --rm -it --restart=Never \
  --image=curlimages/curl:latest \
  -- curl -v http://noetl.noetl.svc.cluster.local:8082/api/health
```

#### Common Issues

| Issue | Solution |
|-------|----------|
| Pod stuck in Pending | Check resource quotas, node capacity |
| CrashLoopBackOff | Check logs, verify NATS/server connectivity |
| ImagePullBackOff | Verify registry credentials, image exists |
| Connection refused | Check service endpoints, network policies |

---

## Configuration Reference

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `WORKER_ID` | Unique worker identifier | Auto-generated UUID |
| `WORKER_POOL_NAME` | Pool name for grouping workers | `default` |
| `NOETL_SERVER_URL` | Control plane server URL | `http://localhost:8082` |
| `NATS_URL` | NATS server connection URL | `nats://localhost:4222` |
| `NATS_STREAM` | JetStream stream name | `noetl_commands` |
| `NATS_CONSUMER` | Consumer name | `worker-pool` |
| `WORKER_HEARTBEAT_INTERVAL` | Heartbeat interval (seconds) | `15` |
| `WORKER_MAX_CONCURRENT` | Max concurrent tasks | `4` |
| `RUST_LOG` | Log level configuration | `info` |

### Helm Values

See [values.yaml](https://github.com/noetl/noetl/blob/master/automation/helm/noetl/values.yaml) for complete configuration options.

---

## API Reference

### Health Check

The worker pool exposes health information via the control plane API:

```bash
curl http://noetl-server:8082/api/workers
```

### Supported Tool Configurations

See individual tool documentation:
- [Shell Tool](./tools/shell)
- [HTTP Tool](./tools/http)
- [PostgreSQL Tool](./tools/postgres)
- [DuckDB Tool](./tools/duckdb)
- [Snowflake Tool](./tools/snowflake.md)
- [Transfer Tool](./tools/transfer.md)
- [Script Tool](./tools/script.md)
