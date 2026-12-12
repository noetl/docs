# Shell Tool

Run a shell command on the worker.

## Basic Usage

```yaml
- step: list_files
  tool:
    kind: shell
    command: ls -la
  next:
    arcs:
      - step: end
```

## Notes

- `command` is one string, run with `sh -c` (set `shell` to use another shell). A
  `cmds` list is not read.
- `cwd`, `env` and `timeout_seconds` are optional. `env` is applied last. From
  noetl-tools 6.3.0 the inherited worker environment is filtered; see
  [Subprocess environment](/docs/reference/tools/subprocess_environment).
- The result is `{exit_code, stdout, stderr}`; a non-zero exit code fails the step.
- Prefer the dedicated tools for database or HTTP work.
