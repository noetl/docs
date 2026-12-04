---
sidebar_position: 6
title: Container Tool
description: Fields and callback behaviour for kind container, which starts a Kubernetes Job
---

# Container Tool

`kind: container` creates a Kubernetes Job and returns at once. Source:
`noetl-tools/src/tools/container.rs` (4.7.1).

The worker does not wait for the Job. It frees its slot, and the step stays open until
something reports that the Job ended:

- the `noetl-k8s-watcher`, which calls the server's container-callback endpoint (the
  default path); or
- the worker's own poll, when the worker runs with `NOETL_CONTAINER_COMPLETION_POLL=true`
  (cadence `NOETL_CONTAINER_POLL_INTERVAL_SECS`, default 5 s, backing off to
  `NOETL_CONTAINER_POLL_MAX_INTERVAL_SECS`, default 30 s; gives up after
  `NOETL_CONTAINER_POLL_MAX_WAIT_SECS`, default 24 h). Do not run both against the same
  Jobs, or the step is resumed twice.

With neither, a container step never completes.

## Example

```yaml
- step: train_model
  tool:
    kind: container
    image: gcr.io/my-project/trainer:v1.2.3
    command: ["./train"]
    args: ["--epochs", "100"]
    env:
      - name: TRAINING_RUN
        value: "{{ workload.run_id }}"
      - name: API_KEY
        value_from:
          secret_name: ml-secrets
          secret_key: openai_api_key
    resources:
      requests: { cpu: "2", memory: "4Gi" }
      limits: { cpu: "4", memory: "8Gi" }
    timeout_seconds: 7200
    service_account: noetl-container-job
    namespace: noetl
  next:
    arcs:
      - step: end
```

## Fields

| Field | Meaning |
|---|---|
| `image` | Container image. Required. |
| `command`, `args` | Lists of strings. |
| `env` | List of `{name, value}` or `{name, value_from: {secret_name, secret_key}}`. Numbers and booleans in `value` are turned into strings. |
| `resources` | `requests` and `limits` with `cpu` and `memory`. |
| `timeout_seconds` | Job deadline. |
| `service_account`, `namespace` | Where the Job runs. |
| `backoff_limit`, `restart_policy` | Job retry settings. |
| `node_selector`, `tolerations`, `volumes`, `volume_mounts` | Pod placement and storage. |

The older shape with `runtime:` and `script:` blocks is not read by this tool. To run a
script from a URI in a Job, use `kind: script`; see [Script tool](/docs/features/tools/script).

## Result

The tool returns `{job_name, job_uid, namespace, labels}` straight away. The step's final
result comes from the watcher's callback, or the worker's poll, when the Job ends.
