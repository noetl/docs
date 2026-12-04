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
