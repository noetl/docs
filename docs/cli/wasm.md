---
sidebar_position: 5
title: "Local kind: wasm"
description: Run a compiled WebAssembly module as a step on the local runtime (noetl cli v9.21.0, noetl-wasm-host 0.2.0)
---

# `kind: wasm` on the local runtime

Since **noetl cli v9.21.0** a step can run a compiled WebAssembly module on the local runtime
(`noetl run -r local`). The CLI uses the `noetl-wasm-host` crate (0.2.0), the wasmtime host
extracted from noetl-worker so that the CLI's local runtime and the worker can share one host
and one wasmtime pin. Source:
[docs/wasm.md](https://github.com/noetl/cli/blob/v9.21.0/docs/wasm.md) and
[wasm-host/README.md](https://github.com/noetl/cli/blob/v9.21.0/wasm-host/README.md), checked
against the v9.21.0 source.

```yaml
- step: score
  tool:
    kind: wasm
    module: score.wasm          # .wasm (or WebAssembly text in .wat), relative to the playbook
    entry: run                  # the export to call (default: run)
    input:                      # rendered, then passed as JSON bytes
      rows: "{{ load.rows }}"
```

| Key | Meaning |
|---|---|
| `module` | Path of the module, relative to the playbook. A file that is not `.wat` must start with the wasm header, so a wrong path fails with "not a wasm module" instead of being parsed as text |
| `entry` | The export to call (default `run`) |
| `input` | Rendered, then passed to the module as JSON bytes. Without `input:` the module gets zero bytes, not `null` |
| `plugin` | Distributed form only (see below) |

## The module ABI

The ABI is the one the worker's plug-in host uses:

- `alloc(len: i32) -> i32` returns a buffer for the input.
- `<entry>(ptr: i32, len: i32) -> i64` returns `(out_ptr << 32) | out_len`.
- The module must export `memory`.

## The step result

The result is built from the output bytes:

- JSON output becomes that value, so `{{ score.field }}` works;
- other UTF-8 output becomes a string;
- anything else becomes `{"output_b64": "..."}`.

As with other tools, a result string that holds JSON is read as JSON by later steps.

## Limits

These limits apply to every call, and each failure names the limit that was hit.

| Variable | Default |
|---|---|
| `NOETL_WASM_FUEL` | 10,000,000,000 fuel units |
| `NOETL_WASM_TIMEOUT_MS` | 30,000 ms |
| `NOETL_WASM_MAX_MEMORY_MB` | 1,024 MiB |

The module file itself may be at most 64 MiB.

## Capabilities

On the local runtime a module gets **no host capabilities**:

- calls to `noetl.event_publish`, `noetl.result_put` and `noetl.object_put` return "denied" (status 3);
- `noetl.emit` links, but the values it emits are discarded;
- a module that imports anything else, such as WASI, fails to instantiate.

## Compiled-module cache

- **In process (always).** The CLI compiles a module once per process and reuses it by
  path and sha256. An edited file recompiles.
- **On disk (library option, not switched on by the CLI).** `noetl-wasm-host 0.2.0` can keep
  compiled modules on disk: an embedding program calls `enable_disk_cache(dir)`, and
  `disk_cache::default_dir()` reads `NOETL_WASM_CACHE_DIR` (`off` or empty disables it), then
  `$XDG_CACHE_HOME/noetl/wasm`, then `~/.cache/noetl/wasm`. In **noetl cli v9.21.0** nothing in
  the CLI calls `enable_disk_cache`, so `noetl run`, `serve` and `subscribe` do not use the disk
  cache, and `NOETL_WASM_CACHE_DIR` has no effect on them.

:::warning[Treat the disk cache as native code]
A disk-cache entry is compiled native code. The host loads only files with mode 0600 owned by
the current user, in a 0700 directory owned by that user. That keeps out other users, not other
code running as the same user: anything that can write a file there as that user can run code
outside the wasm sandbox. Leave the cache off wherever untrusted playbooks or bundles run as
the same user, and never share a cache directory across trust domains (for example a volume
mounted into pods of different tenants).
:::

## Distributed form

`plugin: { path, version, entry? }` names a module in the server's plug-in registry, and the
worker runs it. The local runtime refuses that form and points you to `--runtime distributed`.
Giving both `module:` and `plugin:` is an error.

## Not supported yet

- **Bundles.** A bundle cannot carry module files, so `noetl compile` refuses a playbook with a
  `kind: wasm` step, and the runner refuses one found in a hand-built `.noetl` bundle.
- **Plugins.** `plugin://` modules are not supported.

## See also

- [Bundles, signing and capabilities](/docs/cli/bundles)
- [Tools overview](/docs/reference/tools/) (the worker side of `kind: wasm`)
