---
sidebar_position: 1
title: API Integration Examples
description: Examples of integrating with external APIs
---

# API Integration Examples

This section contains examples of integrating NoETL with various external APIs and services.

:::tip[Working Examples]
Complete integration playbooks are available in the repository:
- [tests/fixtures/playbooks/api_integration/](https://github.com/noetl/noetl/tree/master/tests/fixtures/playbooks/api_integration) - Auth0, webhook handlers
- [tests/fixtures/playbooks/oauth/](https://github.com/noetl/noetl/tree/master/tests/fixtures/playbooks/oauth) - Google Cloud, Interactive Brokers
- [tests/fixtures/playbooks/examples/](https://github.com/noetl/noetl/tree/master/tests/fixtures/playbooks/examples) - HTTP, variables, weather
:::

## Available Integrations

### Authentication & OAuth
- **Auth0**: User authentication with OAuth implicit flow
- **Google OAuth**: Service account and user credential authentication
- **Google Secret Manager**: Secure secrets access with OAuth tokens

### Cloud Storage
- **DuckDB + GCS**: Analytics over files in cloud storage, with DuckDB's own `gs://` support
- **Google Cloud Storage**: server v4.0.0 rejects `kind: gcs`. The hint is
  "no worker implements it; no direct replacement". See the
  [GCS tool page](/docs/reference/tools/gcs). Reading a script from `gs://` is
  `source.type: gcs` on `kind: python`, which is not the retired kind. For local
  CLI runs (`noetl run ... -r local`), see the local-CLI-only
  [Object Store tool](/docs/reference/tools/object_store) (`kind: object_store`,
  `provider: gcs | s3`).

### Quantum Workloads
- **Quantum Networking Runner**: Bell-state workflow via NVIDIA simulator mode or IBM Runtime API mode

### Data Sources
- **PostgreSQL**: Direct database operations and bulk transfers
- **Snowflake**: Data warehouse queries and cross-platform transfers
- **DuckDB/DuckLake**: In-memory analytics and distributed queries

## Building Your Own Integration

NoETL's HTTP tool makes it easy to integrate with any REST API:

```yaml
- step: call_api
  tool:
    kind: http
    method: POST
    url: "https://api.example.com/endpoint"
    auth: example_api        # a registered credential of type bearer, api_key or basic
    headers:
      Content-Type: application/json
    json:
      data: "{{ workload.data }}"
  next:
    arcs:
      - step: end
```

The worker fetches the `example_api` credential and adds the matching `Authorization` (or
API key) header. Use `url`, not `endpoint`, and `json` (or `form`, `body`) for the request
body; `payload` is not read by the `http` tool.

See the [HTTP Tool Reference](/docs/reference/tools/http) for more details.

## Contributing Examples

Have an integration you'd like to share? Open a pull request on [GitHub](https://github.com/noetl/noetl).
