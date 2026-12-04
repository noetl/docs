# Container tool (playbook authoring)

Use `kind: container` in `step.tool` to start a Kubernetes Job. The worker returns at
once; the step completes when the Job ends (reported by `noetl-k8s-watcher`, or by the
worker's own poll when `NOETL_CONTAINER_COMPLETION_POLL=true`).

## See also
- [Container tool reference](/docs/reference/tools/container)
- [Script tool](/docs/features/tools/script)
