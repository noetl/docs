# Rhai Tool

Run Rhai scripts for small, fast transformations on the worker.

## Basic Usage

```yaml
- step: compute_token
  tool:
    kind: rhai
    code: |
      let token = "abc";
      #{ auth_token: token }
  next:
    arcs:
      - step: end
```

## Notes

- The value of the last expression is the step result; return a map literal like
  `#{ key: value }`.
- `args` passes values in as string variables; the step context variables are in scope too.
- Source: `noetl-tools/src/tools/rhai.rs` (4.7.1).

## Rhai in compiled playbooks (server 4.6.0)

Since noetl/server 4.6.0 ([server#600](https://github.com/noetl/server/pull/600)), a compiled
(WASM) playbook may contain `kind: rhai` steps that are **pure**:

- `code` and `args` are literal (no `{{`, `{%` or `{#`) and the step has no `auth`;
- the script calls none of the host-only functions (`http_*`, `timestamp*`, `sleep*`,
  `random_*`, `get_gcp_token`, the credential helpers) and none of `eval`, `Fn`, `call`,
  `curry`, `import`.

The check is `noetl-rhai-pure` 0.1.1 (rhai pinned to `=1.26.1`), and it is only compiled in
with orchestrate-core's optional `rhai-purity` feature, which the compiled-playbook builder
enables and the server binary does not. A compiled rhai step also runs under limits the worker
does not apply (10,000,000 operations, 64 call levels), so a very long script can pass on a
worker and fail when compiled. Running `kind: rhai` steps on workers is unchanged. Details:
[Server 4.5–4.9 Operator Notes](/docs/operations/server-4.5-4.9#compiled-rhai-460).
