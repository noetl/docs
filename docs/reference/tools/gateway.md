---
sidebar_position: 23
sidebar_label: gateway (retired)
title: Gateway tool (retired)
description: kind gateway is retired. Server v4.0.0 rejects it; use kind http.
---

# Gateway tool (retired)

:::warning[Retired in server v4.0.0]
Server v4.0.0 rejects `kind: gateway`. Registration and `/api/dsl/validate` fail with
the message below. There is no override. `kind: http` is admitted and executed by
workers. Source: `ToolKind::retirement()` in
[orchestrate-core/src/playbook.rs](https://github.com/noetl/server/blob/v4.0.0/orchestrate-core/src/playbook.rs)
([v4.0.0](https://github.com/noetl/server/releases/tag/v4.0.0)).

```text
step '<name>' uses tool kind 'gateway', which no worker executes (retired); use `kind: http`.
```
:::

This page is the retired **tool kind**. It is not the NoETL gateway service.

```yaml
# Before — rejected by server v4.0.0
- step: call_api
  tool:
    kind: gateway
    method: GET
    url: "{{ workload.api_url }}/items"

# After
- step: call_api
  tool:
    kind: http
    method: GET
    url: "{{ workload.api_url }}/items"
```

## See also

- [HTTP tool](/docs/reference/tools/http)
- [Tools overview](/docs/reference/tools/)
