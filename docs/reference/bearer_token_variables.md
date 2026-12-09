# Bearer Tokens and Execution Context 

:::caution[Not the current runtime]
This page was written as a design document, partly for the retired Python runtime, and
describes constructs that the Rust server, worker and tools did not implement when
checked (noetl/server v3.165.5, worker v6.19.2, tools v4.7.3). What differs:

- `set_ctx` / `set_iter` do not exist; a policy rule writes values with `then.set`, and a step with `set:` (`tools/src/tools/task_sequence.rs`, `orchestrate-core/src/state.rs`).
- Policy rules see `output` (`status`, `data`, `error`) and `_attempt`, not `outcome`; there is no `_prev` (`task_sequence.rs`).

For what runs today, use the [DSL overview](/docs/reference/dsl/), the
[Generated DSL reference](/docs/reference/dsl/generated/) and
[The NoETL Book](https://book.noetl.dev) Chapters 4 to 7.
:::


current DSL separates **secrets/tokens** from general execution state:

- **Secrets/tokens:** resolved via root `keychain` and referenced via `auth:` (preferred) or `keychain.*` (read-only templating).
- **Execution state:** stored in `ctx` (execution scope) and `iter` (iteration scope) via task policy patches (`set_ctx`, `set_iter`).

## Hard rule (security)

Decrypted bearer tokens MUST NOT be written to:
- the event log
- `outcome.result`
- `ctx` or `iter`

Prefer `auth:` references so the runtime can inject credentials into tools without exposing token bytes.

---

## Standard variable scopes (reminder)

- `workload.*` — immutable merged input
- `ctx.*` — mutable execution-scoped state (non-secret)
- `iter.*` — mutable iteration-scoped state (non-secret)
- `args.*` — token payload from `next.arcs[].args`

See `documentation/docs/reference/variables_v2.md` and `documentation/docs/reference/dsl/step_spec.md`.

---

## Recommended pattern: OAuth/keychain + HTTP auth reference

Declare credentials in root `keychain`, then reference them from HTTP tasks:

- prefer `auth: <credential_name>` (runtime injects token)
- or template read-only `keychain.*` into headers when necessary (ensure redaction)

See:
- `documentation/docs/reference/auth_and_keychain_reference.md`
- `documentation/docs/reference/tools/http.md`

---

## Legacy note: “execution variables” / `/api/vars/*`

Older runtimes supported execution-scoped variables and patterns like:
- `auth.bearer: true`
- `variable: my_token`

current DSL deprecates this as a user-facing feature:
- for **non-secret** values, treat it as a compatibility layer for `ctx` patches
- for **secrets/tokens**, do not persist them in variables at all (use keychain/auth)
