---
sidebar_position: 12
sidebar_label: agent (flag-gated)
title: Agent tool
description: kind agent is flag-gated and off by default. It is not retired.
---

# Agent tool

`kind: agent` is a live tool kind. Server v4.0.0 does not retire it. It is flag-gated,
and the default is off.

:::warning[Flag-gated, off by default]
From server v4.10.0, the server accepts `kind: agent` when `NOETL_TOOL_KIND_AGENT` is
`1`, `true`, `yes` or `on` (trimmed, any case); it fails closed, so unset or any other
value leaves the kind refused ([server#639](https://github.com/noetl/server/pull/639); `ToolKindGates::OFF`,
`ToolKindGates::from_lookup`). Before v4.10.0, only the exact string `true` was
accepted. With the gate closed, registration and `/api/dsl/validate` fail with
`step '<name>' uses tool kind 'agent', which is recognised but disabled on this server; NOETL_TOOL_KIND_AGENT=true enables it`.
Flipping the flag needs a server restart.

Accepting the kind is not enough to run it. The worker registers the agent tool only
when it starts with `NOETL_WORKER_AGENT_TOOL=true` (default off). Without that flag the
worker fails the command as an unknown tool. The shared pool refuses
`framework: claude-code`. A playbook-bound `tools:` entry (`playbook: <path>`) is refused
before the first model call unless the worker also sets
`NOETL_WORKER_AGENT_PLAYBOOK_TOOLS=true`.

Source: `ToolKindGates`, `ToolKind::gate_env`, and `ToolKind::worker_gate_env` in
[orchestrate-core/src/playbook.rs](https://github.com/noetl/server/blob/v4.0.0/orchestrate-core/src/playbook.rs)
([v4.0.0](https://github.com/noetl/server/releases/tag/v4.0.0)).
:::

| Flag | Process | Default | Effect |
|---|---|---|---|
| `NOETL_TOOL_KIND_AGENT` | server | off (from v4.10.0: `1`, `true`, `yes` or `on`, trimmed, any case; before v4.10.0: strict `true`) | Admit `kind: agent` in an authored playbook |
| `NOETL_WORKER_AGENT_TOOL` | worker | off (strict `true`) | Register the agent tool so a command can run |
| `NOETL_WORKER_AGENT_PLAYBOOK_TOOLS` | worker | off (strict `true`) | Allow a playbook-bound `tools:` entry |

```yaml
- step: analyze
  tool:
    kind: agent
    framework: claude
    model: "{{ workload.model }}"
    prompt: "{{ workload.prompt }}"
```

`framework: claude` and `framework: claude-code` are the frameworks named on the kind.
The shared worker pool refuses `framework: claude-code`.

From noetl-tools 6.3.0 the claude-code process inherits a filtered worker environment, and
the step has no `env:` block, so a hard-denied name can never reach it. See
[Subprocess environment](/docs/reference/tools/subprocess_environment).

## See also

- [Subprocess environment](/docs/reference/tools/subprocess_environment) (`NOETL_SUBPROCESS_ENV_MODE`, `NOETL_SUBPROCESS_ENV_PASSTHROUGH`)
- [MCP tool](/docs/reference/tools/mcp) (`NOETL_TOOL_KIND_MCP`, also off by default)
- [Agent orchestration](/docs/ai-meta/agent-orchestration)
- [Tools overview](/docs/reference/tools/)
