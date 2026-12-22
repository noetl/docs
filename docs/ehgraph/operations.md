---
sidebar_position: 3
title: Operations
description: Running ehgraph - health, metrics, backup and restore, compaction and memory budgets.
---

# Operations

ehgraph at git `f200516`. Long form:
[The NoETL Book, 15.6](https://book.noetl.dev/ch15-06-operations.html).

## Health and metrics

- `GET /healthz` returns `instance_id`, `domain`, `role` and `state` (`serving` once the
  process holds the data-directory lock).
- `GET /metrics` is Prometheus text; every series carries `instance_id` and `domain`.

## Backup and restore

`backup_prefix` picks the target (`crates/ehgraph-backup/src/lib.rs`):

| Prefix | Target |
|---|---|
| a filesystem path | a directory |
| `gs://<bucket>/<prefix>` | Google Cloud Storage |

Any other scheme is refused; S3 is not a target at this revision.

- Immutable objects are put-if-absent (`ifGenerationMatch=0` on GCS); per namespace the
  manifest is written after its parts and the head after the manifest; `checkpoint.json` is
  written last. ehgraph never deletes from a backup prefix.
- GCS auth is `[backup] auth = "metadata"` by default (Workload Identity), or `env:VAR`, or
  `none` for an emulator. Transient errors are retried 4 times.
- A ship runs from the process that holds the lock: every `backup_interval_s` (0 = only when
  asked), `POST /v1/admin/backup` with an operator grant, or `EhGraph::backup_now`. The
  `ehgraph backup` CLI takes the lock, so it fails while a server or embedding host is up.
- Restore is offline, into an empty data directory, and format-checks `checkpoint.json` first.
- **RPO** is the unshipped tail: `backup_interval_s + seal_max_age_s` (60 s with the example
  config, a target, not a measurement). **RTO** is copy plus replay; the 15-minute target in
  `docs/wiki/Operations.md` has not been measured.
- Series: `ehgraph_backup_lag_versions`, `ehgraph_backup_lag_seconds`,
  `ehgraph_backup_failures_total`, `ehgraph_backup_last_shipped_timestamp_seconds`.

## Compaction (off by default)

```toml
[store]
compaction = true      # default false
compact_min_parts = 8  # default 8
```

With compaction on, shipped sealed parts that a retained snapshot covers are folded away after
each successful backup. A part that was never backed up is never dropped. Without compaction
the change log, and replay on open, grow for the life of a namespace.

## Memory budgets

For anything the config leaves unset, budgets derive from the host's memory limit: the
resident graph gets 10%, sessions together get 10%, and one session gets a quarter of the
session budget (each at least 16 MiB). Open **refuses** if graph plus session budgets exceed
half the host. With no detectable limit, the graph is capped at 256 MiB. noetl-server sets no
`[budgets]` of its own, so an armed embedded graph takes the derived numbers;
`graph.instance.info` reports them (`ehgraph_budget_bytes{kind}`,
`ehgraph_resident_graph_bytes`).

On overflow the server drops only closed or expired sessions, then returns
`MEMORY_BUDGET_EXCEEDED`; it does not evict an active session. An embedding host must call
`start_maintenance` (noetl-server does), or idle sessions never expire.

:::note[Pages behind the code]
At `f200516`, ehgraph's own `docs/wiki/Roadmap.md` still lists "an S3 or GCS client" and
compaction as not in this release, `docs/wiki/Architecture.md` describes the backup prefix as a
stand-in for an object store, and `docs/wiki/Embedding.md` names the older server pin
`760f572`. The code has a GCS client and compaction (off by default), and the server pins
`f200516`. This page follows the code.
:::

## Read-only mmap snapshots and tenant isolation

For `STORE_FORMAT 3` read-only `mmap` CSR snapshots (landed in
[noetl/ehgraph PR #51](https://github.com/noetl/ehgraph/pull/51) `fbc9594`, tagged in
[`v0.2.0`](https://github.com/noetl/ehgraph/tree/v0.2.0) `60d3e7a`),
container OS and base image guidance, and measured multi-tenant isolation benchmarks across
rootless `crun`, gVisor (`runsc`), and Firecracker microVMs, see
[Read-only mmap snapshots and tenant isolation](./tenant-isolation).
