---
sidebar_position: 24
sidebar_label: gcs (retired)
title: GCS tool (retired)
description: kind gcs is retired. Server v4.0.0 rejects it, and there is no direct replacement.
---

# GCS tool (retired)

:::warning[Retired in server v4.0.0]
Server v4.0.0 rejects `kind: gcs`. Registration and `/api/dsl/validate` fail with
the message below. There is no override, and no worker registers a `gcs` tool. The
kind still decodes if a stored command names it, but a playbook that uses it is not
admitted. Source: `ToolKind::retirement()` in
[orchestrate-core/src/playbook.rs](https://github.com/noetl/server/blob/v4.0.0/orchestrate-core/src/playbook.rs)
([v4.0.0](https://github.com/noetl/server/releases/tag/v4.0.0)).

```text
step '<name>' uses tool kind 'gcs', which no worker executes (retired); no worker implements it; no direct replacement.
```
:::

There is no direct replacement, so there is no after example. The server comment on
`ToolKind::Gcs` says `kind: provider` is a noetl-tools tool but not a kind this server
admits, and `output.store` is dropped by the server, so neither is recommended.

```yaml
# Rejected by server v4.0.0. No direct replacement.
- step: save_object
  tool:
    kind: gcs
    destination: gs://my-bucket/path/object
```

These are different mechanisms, not a replacement for the kind:

- A Python or script step can read a script from `gs://` with `source.type: gcs`
  ([Python tool](/docs/reference/tools/python)). That `type` is a script source, not
  `kind: gcs`.
- Calling the GCS JSON API is `kind: http`.

## Local CLI runtime alternative

For playbooks executed locally with `noetl run ... -r local` (`noetl/cli` `v9.28.0` /
`noetl-tools` `6.7.0`), use [`kind: object_store`](/docs/reference/tools/object_store)
with `provider: gcs`. It supports native GCS bucket and object operations,
`STORAGE_EMULATOR_HOST`, and templated per-tenant `auth:`, but it is
**local-CLI-only** — `noetl/server` still rejects both `kind: gcs` and
`kind: object_store`.

## See also

- [Object Store tool (local CLI)](/docs/reference/tools/object_store)
- [Tools overview](/docs/reference/tools/)
