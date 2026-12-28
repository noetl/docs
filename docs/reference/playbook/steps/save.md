# Storage/save in steps — current DSL

:::caution[Not the current runtime]
This page was written as a design document, partly for the retired Python runtime, and
describes constructs that the Rust server, worker and tools did not implement when
checked (noetl/server v3.165.5, worker v6.19.2, tools v4.7.3). What differs:

- `set_ctx` / `set_iter` do not exist; a policy rule writes values with `then.set`, and a step with `set:` (`tools/src/tools/task_sequence.rs`, `orchestrate-core/src/state.rs`).
- There is no step-level `sink:` or `save:` key; write results with a tool (for example a `postgres` item in a tool list).
- Server v4.0.0 rejects `kind: gcs`. It is not one of the "normal tools" for persisting data on server/worker, and there is no direct server replacement. See the [GCS tool page](/docs/reference/tools/gcs). For local CLI runs (`noetl run ... -r local`), use the local-CLI-only [Object Store tool](/docs/reference/tools/object_store) (`kind: object_store`, `provider: gcs | s3`).

For what runs today, use the [DSL overview](/docs/reference/dsl/), the
[Generated DSL reference](/docs/reference/dsl/generated/) and
[The NoETL Book](https://book.noetl.dev) Chapters 4 to 7.
:::


current DSL removes the step-level `sink:` / `save:` blocks.

Storage is a **pattern**:
- use normal tools (postgres/duckdb/gcs/nats/…) to persist data
- return a reference (ResultRef / TempRef) for large payloads
- optionally patch non-secret metadata into `ctx`/`iter` via task policy (`set_ctx` / `set_iter`)

## See also
- Result storage (standard): `documentation/docs/reference/result_storage.md`
- ResultRef / TempRef: `documentation/docs/reference/tempref_storage.md`
- Scopes (`workload/ctx/iter`): `documentation/docs/reference/variables_v2.md`
