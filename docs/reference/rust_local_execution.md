# NoETL Rust Local Execution

:::caution[Design intent, not what CLI v6.4.5 does]
This page states what local mode *should* preserve. The local runtime in CLI v6.4.5
(`src/playbook_runner.rs`) does not do that today. It runs a smaller dialect:

- no tool lists, so no `spec.policy.rules` retry/jump;
- no `loop:` and no `set:` (both parsed, then ignored);
- no `step.spec.policy.admit` (the server does not implement it either);
- tool kinds limited to `shell`, `http`, `playbook`, `duckdb`, `auth`, `sink`, `rhai`, `provider`, `agent`, `mcp` and `noop`;
- `case:` blocks and `vars:` still work locally, though the server refuses `case:`.

The `set_ctx` / `set_iter` actions listed below do not exist on any runtime; the
server uses `set:` (`orchestrate-core/src/state.rs`). Whether the local runtime should
converge on the server dialect is an **open owner decision**. This page is left as written
until that decision is made. For what each runtime does today, see
[Local Playbook Execution](/docs/cli/local_execution).
:::

This document describes the Rust implementation for **local mode** execution of **current DSL** playbooks.

Local mode is intended for development, testing, and CI/CD. Conceptually, the control-plane and data-plane run in a single process, but the **standard semantics remain the same**.

## Quick start

```bash
# Execute a playbook in local mode
noetl run ./playbook.yaml -r local

# With workload overrides
noetl run ./playbook.yaml -r local --set key=value

# Target a specific step label (runtime-defined)
noetl run ./playbook.yaml -r local --target my_step

# Dry-run (validate only)
noetl run ./playbook.yaml -r local --dry-run
```

## current DSL semantics (what local mode must preserve)

- **Step admission (server semantics):** `step.spec.policy.admit.rules`
- **Task execution (worker semantics):** `step.tool` pipeline; task outcome handling via `task.spec.policy.rules`
- **Routing (server semantics):** `step.next.spec` + `step.next.arcs[]` guarded by `when`
- **Loops:** `step.loop` (not a tool kind); per-iteration state lives in `iter.*`
- **One conditional keyword:** `when` (no legacy `eval`/`expr`/`case`)

Standard references:
- `documentation/docs/reference/dsl/step_spec.md`
- `documentation/docs/reference/dsl/playbook_structure.md`
- `documentation/docs/reference/dsl/implement_agent_instructions.md`

## Deprecated legacy features (not Standard)

Local mode should not depend on legacy constructs such as:
- playbook-root `vars`
- step-level `retry:` wrappers
- `step.when`
- `next: [ ... ]` list routing

Use the standard equivalents:
- `ctx` / `iter` via `set_ctx` / `set_iter` in task policy
- `task.spec.policy.rules`
- `step.spec.policy.admit.rules`
- `next.spec` + `next.arcs[]`

## Minimal Standard example

This example sticks to what both runtimes run today: a single `http` tool, a plain arc
and a `noop` end. The policy-rule version the page used to show runs only on the server.

```yaml
apiVersion: noetl.io/v2
kind: Playbook

metadata:
  name: local_example
  path: examples/local_example

workload:
  api_url: "https://httpbin.org"

workflow:
  - step: start
    tool:
      kind: http
      method: GET
      url: "{{ workload.api_url }}/get"
    next:
      arcs:
        - step: end

  - step: end
    tool:
      kind: noop
```

## Tool support

Tool availability in local mode is runtime-defined. Prefer documenting and validating against the standard tool docs:
- `documentation/docs/reference/tools/index.md`
- `documentation/docs/reference/tools/http.md`
- `documentation/docs/reference/tools/postgres.md`
- `documentation/docs/reference/tools/python.md`
- `documentation/docs/reference/tools/duckdb.md`
