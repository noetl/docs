---
sidebar_position: 2
title: Model and queries
description: ehgraph's labeled property graph with history, its tools, the openCypher subset, Query API v2, Bolt and transactions.
---

# Model and queries

ehgraph at git `f200516`. Sources: `crates/ehgraph-*` and the in-repo wiki
([`docs/wiki`](https://github.com/noetl/ehgraph/tree/main/docs/wiki)). Long form:
[The NoETL Book, 15.2 to 15.4](https://book.noetl.dev/ch15-02-model.html).

## The model

| In the store | What a query sees |
|---|---|
| a **namespace** | the graph; the request chooses it (`namespace`, `/db/{namespace}`, or Bolt `database=`) |
| a node's `type`, exactly one | its label: `(n:AccessPoint)` matches `type = "AccessPoint"`; no type, or a second one, is refused |
| an edge's `type` | the relationship type; edges are directed |
| `props` (string, int, float, bool, timestamp, list, map) | properties; a timestamp reads back as `{"$timestamp": "<rfc3339>"}` |
| a caller-chosen string `id` | the reserved property `id`; `{id: ...}` is a direct lookup |
| default edge id `edge:{src}:{type}:{dst}:{origin}` | one relationship per `(start, type, end)` unless the write gives an `id` |

- An edge whose `src` or `dst` is missing or inactive is rejected, and the whole batch with
  it. No placeholder node is created.
- `data_dir/schemas/<namespace>.json` turns on validation for a namespace; `"strict": true`
  accepts only declared types and enforces `required` properties.
- Each element also carries `first_seen`, `last_seen`, `source`, `origin`, `execution_id` and
  `version_updated` (Cypher: `eh.firstSeen`, `eh.lastSeen`, `eh.source`, `eh.origin`,
  `eh.executionId`, `eh.version`, `eh.active`).
- **Deleting keeps history.** `DELETE` and `graph.deactivate` soft-deactivate and bump
  `version_updated`. Reads see active elements unless they ask for `active: false` or
  `active: "any"`. `MERGE` on a deactivated id reactivates it.

### The change log is the authority

Each namespace has a monotonic `graph_version`. A write batch is one framed record
(`magic || version || length || crc32 || json body`, magic `EHGR`), acknowledged only after
it is fsynced and the head pointer is published. Parts seal at 8 MiB, 1,024 records or
**30 seconds** (the age seal is on by default, `crates/ehgraph/src/config.rs`).

- Replaying a batch with the same idempotency key, or an identical upsert, changes nothing.
  Keys are kept for `[store] idempotency_window_s` (24 h, on the log clock) and up to
  `idempotency_max_keys` (100,000). The same key with a different payload is `CONFLICT`.
- Materialized state and session graphs are derived; deleting `namespaces/<name>/derived/`
  rebuilds them.
- `graph.snapshot.create` writes an Arrow IPC snapshot. A **session** (`graph.session.open`)
  pins a scope (full, filter, k-hop or snapshot) at one `graph_version`, built as Arrow
  batches plus a CSR adjacency index. Sessions are read-only (`READ_ONLY_SESSION`); idle
  timeout 300 s, maximum lifetime 24 h.
- One process holds an exclusive lock on `data_dir/LOCK`. `role = "replica"` and
  `role = "standby"` return `UNAVAILABLE`.

## Interfaces

| Interface | Route | Notes |
|---|---|---|
| MCP | `POST /mcp` (JSON-RPC: `initialize`, `ping`, `tools/list`, `tools/call`); `GET /mcp/tools` | what a `kind: mcp` playbook step uses |
| HTTP tools | `POST /v1/tools/{tool}` | same arguments as `tools/call` |
| Cypher over HTTP | `POST /v1/cypher` | same body and envelope as `graph.cypher` |
| Neo4j Query API v2 | `POST /db/{namespace}/query/v2`; transactions under `.../query/v2/tx` | plain-JSON Neo4j HTTP shape |
| Bolt 5.0, falling back to 4.4 | `[bolt] listen = "..."` in the **standalone** server's config | off unless configured; `bolt://` only (no TLS, no `neo4j://` routing); not on the embedded graph |

Embedded in noetl-server, every HTTP route is under `/ehgraph/noetl-cluster`, for example
`/ehgraph/noetl-cluster/db/{namespace}/query/v2`.

Responses use one envelope: `{ok, instance_id, domain, graph_version, data, truncated?,
next_cursor?}`, or `ok: false` with `error.code` (`NOT_FOUND`, `INVALID_ARGUMENT`,
`UNAUTHORIZED`, `SESSION_EXPIRED`, `MEMORY_BUDGET_EXCEEDED`, `READ_ONLY_SESSION`, `CONFLICT`,
`VERSION_CONFLICT`, `UNAVAILABLE`). MCP returns HTTP 200 with `isError`.

### Tools

`graph.upsert`, `graph.deactivate`, `graph.node`, `graph.edge`, `graph.query`,
`graph.neighbors`, `graph.subgraph`, `graph.path`, `graph.cypher`, `graph.tx.begin`,
`graph.tx.run`, `graph.tx.commit`, `graph.tx.rollback`, `graph.snapshot.create`,
`graph.snapshot.info`, `graph.session.open`, `graph.session.refresh`,
`graph.session.close`, `graph.session.info`, `graph.session.list`, `graph.instance.info`,
`graph.backup.status` (the set dispatched in `crates/ehgraph-api/src/dispatch.rs`). The fixed
tools are the stable contract for writers; Cypher is an additional interface over the same
store.

## The openCypher subset

Supported for reads and writes:

- `MATCH`, `OPTIONAL MATCH`, `WHERE`, multiple patterns, direction and type alternatives, named
  paths, `shortestPath`, `allShortestPaths`;
- variable-length paths with trail semantics, capped at **16 hops** (`max_hops`,
  `crates/ehgraph-cypher/src/exec.rs`);
- `WITH`, `UNWIND`, `RETURN` with `DISTINCT`, `ORDER BY`, `SKIP`, `LIMIT`, aggregation, `UNION`,
  `CASE`, list comprehensions, pattern predicates and comprehensions, `EXISTS { pattern }`;
- `CREATE`, `MERGE` (with `ON CREATE SET` / `ON MATCH SET`), `SET`, `REMOVE n.k`, `DELETE`,
  `DETACH DELETE`.

```cypher
MATCH p = shortestPath((a:AccessPoint)-[*..8]->(:Internet))
RETURN a.name, [n IN nodes(p) | n.name] AS via
```

Where it differs from Neo4j, by design: one label per node (no multiple labels, no `:A&B`, no
`REMOVE n:Label`, no unlabeled `CREATE ()`); `DELETE` deactivates; `id(n)` is ehgraph's string
id; an unchanged `MERGE ... SET` writes nothing.

Not supported at `f200516`: `CALL` procedures and subqueries, `COUNT { }`, `FOREACH`,
`LOAD CSV`, `=~`, temporal and spatial types, `reduce()`, schema DDL, `neo4j://` routing.

**Conformance.** On the openCypher TCK release **2024.3** (run 2026-11-10,
`docs/wiki/tck-results.json`): 3,896 scenarios, **2,292 pass**, 434 fail, 1,170 out of model;
**58.8%** of all scenarios and **84.1%** in-model (pass ÷ (pass + fail)). 391 of the 434
failures create a node with no label. Quote the release, the date and both rates, and re-run
`scripts/tck.sh` before quoting a newer number.

## Transactions

| Kind | Where | Guarantee |
|---|---|---|
| conditional commit (`expect`) | `graph.upsert`, `graph.deactivate` by `ids`, `graph.cypher`, `graph.tx.commit`, Query API commit, Bolt `BEGIN` with `tx_metadata.expect` | applies only while every expected element version (and `graph_version`, if sent) holds; otherwise `VERSION_CONFLICT` (409) and nothing is written |
| auto-commit Cypher write | `graph.cypher`, `POST /db/{ns}/query/v2`, Bolt `RUN` outside `BEGIN` | one serializable graph version; a lost race re-runs on the new head up to 3 times, then `VERSION_CONFLICT` |
| multi-statement transaction | `graph.tx.*`, Query API `/tx`, Bolt `BEGIN`/`COMMIT` | snapshot reads, read-your-writes, all statements commit as one version or none do |

```json
"expect": { "graph_version": 9121, "versions": { "gw:1": 9121, "lock:job-7": 0 } }
```

A version of `0` means "must not exist". Concurrency is optimistic: the first committer wins.
The idle timeout is 30 s by default and at most 10 minutes; at most 256 transactions are open
per instance. A caller that depends on `expect` checks that `graph.instance.info` lists
`"expect"` in `features`.
