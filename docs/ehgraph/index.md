---
sidebar_position: 1
title: ehgraph overview
description: ehgraph, NoETL's topology graph database, standalone or embedded in noetl-server, and what it is used for today.
---

# ehgraph: a graph database for topology

[ehgraph](https://github.com/noetl/ehgraph) is the NoETL ecosystem's labeled-property graph
database for **topology**: what is connected to what. One engine runs in two modes, with the
same log format, tools, grants, sessions and budgets in both:

- **Standalone**: the `ehgraph` server, one primary per topology domain (for example
  `ehgraph-network` for qnetmon), deployed as a `replicas: 1` StatefulSet.
- **Embedded**: in-process inside noetl-server, which mounts the `noetl-cluster` domain at
  `/ehgraph/noetl-cluster`.

This section describes ehgraph at git **`f200516`** (2026-11-10). ehgraph had **no release
tag** at that revision. A later release, [`v0.2.0`](https://github.com/noetl/ehgraph/tree/v0.2.0)
(`60d3e7a`), added `STORE_FORMAT 3` read-only `mmap` CSR snapshots (not supported by the `f200516`
embedded pin, which refuses files newer than format 2); see
[Read-only mmap snapshots and tenant isolation](./tenant-isolation). noetl-server has pinned
`f200516` since v3.156.2 and still does at v3.165.5
(`Cargo.toml`, `ehgraph = { git = ..., rev = "f200516..." }`). The long form is
[The NoETL Book, Chapter 15](https://book.noetl.dev/ch15-00-ehgraph.html).

## Three stores, three jobs

| Store | Holds | Authoritative? |
|---|---|---|
| PostgreSQL | the event log (`noetl.event`), the catalog, credentials, commands | **yes**, the system of record |
| EHDB | the command and event buses, a mirror of the event log, the chain store | not yet for state |
| ehgraph | topology graphs: instances, pools, the playbooks they can run, who knows whom | **never**: a read model projected from the instance registry |

ehgraph is **not part of EHDB**. It borrows EHDB's change-log frame design (an append-only log
of framed records, sealed immutable parts, an age seal), but its crates do not link EHDB and it
never stores graph data in an EHDB dataset (ehgraph `README.md`; server `Cargo.toml` pin
comment). The two stores fail, back up and restore independently.

## Status in NoETL today

:::caution[Built, embedded, and not yet used]
- The embedded graph is **off** unless `NOETL_EHGRAPH_EMBEDDED` is exactly `true`
  (server `src/ehgraph_embedded.rs`).
- The registry's topology writer also needs `NOETL_EHGRAPH_TOPOLOGY_WRITER=true` and a
  readable token file with a write grant (`src/instances/graph.rs`).
- **No server code reads the graph**: nothing in the server calls `graph.query`,
  `graph.neighbors`, `graph.path` or `graph.cypher`.
- On production the graph was embedded, the writer was switched on, and the graph was idle:
  `noetl_instance_total{outcome="graph_written"}` was 0 from 2026-11-19 to the reading of
  2026-11-22 (ai-meta wiki Sessions-Log).
:::

Using ehgraph as the read model for runtime topology is the stated direction. Read replicas
and standby are named in the config and refused at open (`UNAVAILABLE`: "read replicas and
standby are not enabled"), and sharding is deferred.

## Embedded in noetl-server

| Switch | Default | What it does |
|---|---|---|
| `NOETL_EHGRAPH_EMBEDDED` | off (must be exactly `true`) | open the embedded graph and mount it at `/ehgraph/noetl-cluster` |
| `NOETL_EHGRAPH_CONFIG` | unset | path to the ehgraph TOML (instance, `data_dir`, `backup_prefix`, budgets, grants); it holds bearer tokens |
| `NOETL_EHGRAPH_HOST_REPLICAS` | unset, which refuses | must be `1` |
| `NOETL_EHGRAPH_HOST_ORDINAL` | derived from `HOSTNAME` | StatefulSet pod index; only `0` may write |
| `NOETL_EHGRAPH_TOPOLOGY_WRITER` | off (must be exactly `true`) | project the instance registry into the graph |
| `NOETL_EHGRAPH_TOPOLOGY_TOKEN_FILE` | unset | bearer token for the writer; it does not start without a readable, non-empty file |
| `NOETL_EHGRAPH_TOPOLOGY_NAMESPACE` | `topology` | the namespace the registry writes |

- The embedded instance serves the HTTP and MCP routes only. It does **not** open a Bolt
  listener.
- It refuses to open unless the deployment declares a single writer: `HOST_REPLICAS=1`, no
  `NOETL_SHARD_COUNT > 1`, no `NOETL_EXECUTION_AFFINITY=true`, and pod ordinal `0`. The
  declaration is not a proof: a host that runs two replicas and declares one defeats it.
- `auth.mode = "disabled"` is refused for an embedded instance unless
  `auth.allow_disabled_embedded = true` is also set, for a local-only host.
- If the armed graph fails to open, the server still serves everything else and every request
  under `/ehgraph/noetl-cluster` answers **503** with the reason.
- An embedded graph rolls back with the server. Every on-disk JSON file carries a `format`
  (`STORE_FORMAT` is 2); a file newer than the build refuses the open rather than dropping
  fields.

### What the registry writes

| Element | Id | Type |
|---|---|---|
| node | `control:<server id>` | `control_plane` |
| node | `instance:<instance id>` | `noetl_instance` |
| node | `pool:<name>` | `pool` |
| node | `playbook:<path or glob>` | `playbook` |
| edge | instance → control | `registered_with` |
| edge | instance → pool | `in_pool` |
| edge | instance → playbook | `can_run` |
| edge | instance → instance | `knows` (live peers only), `delegated_to` (one per handoff) |

Every element carries `source: instance-registry`. A lapsed lease is retired with a soft
`graph.deactivate`, so "who knew whom, and when" stays answerable.

## Next

- [Model and queries](./model-and-query): the data model, openCypher, Query API v2, Bolt and
  transactions.
- [Operations](./operations): health, metrics, backup, compaction and memory budgets.
- [Read-only mmap snapshots and tenant isolation](./tenant-isolation): native `STORE_FORMAT 3`
  read-only `mmap` CSR snapshots, container OS and base images, and measured rootless `crun`,
  gVisor (`runsc`), and Firecracker microVM isolation benchmarks.
