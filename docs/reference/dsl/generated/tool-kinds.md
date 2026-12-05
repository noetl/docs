---
sidebar_position: 3
title: Tool kinds
description: Every tool.kind, whether it is enabled by default, its gate, and whether it is retired.
---

# Tool kinds

:::info[Generated]
Generated from [noetl/server@34cd5b022365](https://github.com/noetl/server/tree/34cd5b02236573080f2c3691f57b39f74f1b4859/orchestrate-core/schema) (orchestrate-core 0.2.2). **Do not edit**: change the Rust types and regenerate. Machine-readable copies live on [noetl.ai](https://noetl.ai).
:::

Each row is one `tool.kind` from `dsl-manifest.json`. **Enabled by default** is the admission
set with every feature gate closed. A gated kind is rejected at registration unless its flag is
the exact string `true`. A **retired** kind is rejected at registration with no override; the
replacement is the server's hint. **Enabled is not executable**: which kinds a worker can actually
run is reported by workers, not by the parser.

| Kind | Enabled by default | Flag | Retired | Replacement |
|---|---|---|---|---|
| `agent` | no | `NOETL_TOOL_KIND_AGENT` | no |  |
| `artifact` | yes |  | no |  |
| `container` | yes |  | no |  |
| `duckdb` | yes |  | no |  |
| `ducklake` | yes |  | no |  |
| `gateway` | no |  | yes | use `kind: http` |
| `gcs` | no |  | yes | no worker implements it; no direct replacement |
| `http` | yes |  | no |  |
| `iterator` | no |  | yes | use `loop:` on the step |
| `mcp` | no | `NOETL_TOOL_KIND_MCP` | no |  |
| `nats` | yes |  | no |  |
| `noop` | yes |  | no |  |
| `playbook` | yes |  | no |  |
| `playbooks` | no |  | yes | use `kind: playbook` |
| `postgres` | yes |  | no |  |
| `python` | yes |  | no |  |
| `rhai` | yes |  | no |  |
| `script` | yes |  | no |  |
| `secrets` | no |  | yes | use a `keychain:` entry |
| `shell` | yes |  | no |  |
| `snowflake` | yes |  | no |  |
| `snowflake_transfer` | no |  | yes | use `kind: transfer` |
| `subscription` | yes |  | no |  |
| `task_sequence` | yes |  | no |  |
| `transfer` | yes |  | no |  |
| `wasm` | yes |  | no |  |
| `workbook` | yes |  | no |  |
