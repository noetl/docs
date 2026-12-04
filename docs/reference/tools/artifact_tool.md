---
sidebar_position: 5
title: Artifact Tool
description: Load a stored step result by its reference with kind artifact
---

# Artifact Tool

`kind: artifact` loads a stored result by its reference. It is a thin wrapper over the
worker's result-fetch tool. Source: `noetl-tools/src/tools/artifact.rs` (4.7.1).

## Example

```yaml
- step: load_full_result
  tool:
    kind: artifact
    action: get
    input:
      result_ref: "{{ ctx.big_result_ref }}"
  next:
    arcs:
      - step: end
```

## Fields

| Field | Meaning |
|---|---|
| `action` | `get` (the default). `put` fails with a configuration error. |
| `input.result_ref` (or `args.result_ref`) | The reference to load. Required. It must be under `input`; a top-level `result_ref` or `uri` is not read. |
| `prefer` | Backend order. By default Arrow Flight first, then HTTP. |
| `flight_endpoint`, `bearer_token`, `tls_ca_path`, `client_cert_path`, `client_key_path` | Connection settings for the fetch. |

There is no `action: put`: a step's result is stored by the worker when the step finishes,
so a playbook stores something by returning it from a step.
