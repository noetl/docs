---
sidebar_position: 7
title: GCS Tool
description: kind gcs is accepted by the server but no worker runs it
---

# GCS Tool

:::warning[No worker runs this kind]
The server accepts `kind: gcs` (it is in `enabled_tool_kinds`), but noetl/worker v6.19.2
has no `gcs` tool registered. A step with `kind: gcs` registers and starts, then fails on
the worker with `Tool not found: gcs`. Checked against `create_default_registry()` in
noetl-tools 4.7.1 and `worker/src/executor/command.rs`.
:::

To work with Google Cloud Storage today:

- **Read a script from GCS:** use `kind: python` with `script: {uri: gs://…, source: {type: gcs}}`
  ([Python tool](/docs/reference/tools/python)), or `kind: script` ([Script tool](/docs/features/tools/script)).
- **Read or write objects from SQL:** use `kind: duckdb` with the `httpfs` extension.
- **Call the GCS JSON API:** use `kind: http` with `auth: { type: gcp_adc }`.
- **Store a large step result:** the worker's result store does this on its own when the
  server's object store is GCS.
