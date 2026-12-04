---
sidebar_position: 1
title: EHDB overview
description: What EHDB is, what it holds in a NoETL deployment today, and what it does not yet hold.
---

# EHDB: the Event Horizon Database

[EHDB](https://github.com/noetl/ehdb) is NoETL's own storage engine: an append-only,
Arrow-native log built for the platform's command bus and event stream. It replaced NATS
JetStream as the transport between the server and the workers, and it is the substrate the
platform is moving more of its state onto.

This section was checked against **ehdb v0.15.1**, the tag that noetl/server v3.165.5 and
noetl/worker v6.19.2 both pin (`ehdb-core`, `ehdb-feed`, `ehdb-l0` in their `Cargo.toml`).
Production facts come from the dated public record in the
[ai-meta wiki](https://github.com/noetl/ai-meta/wiki) and carry their date. For the long
form, see [The NoETL Book, Chapter 13](https://book.noetl.dev/ch13-00-ehdb.html).

## Where EHDB sits

| Store | Runs in | Holds |
|---|---|---|
| command bus | the `cmdbus-writer` StatefulSet (the worker binary in host mode, `NOETL_COMMAND_BUS_HOST=true`) | every command, per pool and shard: `commands.<pool>.shard.<n>` |
| event bus | the same process, its own engine (`NOETL_EVENT_BUS_HOST=true`) | every `noetl.event` on its way to the materializers, the gateway's live feed and its key-value store |
| embedded event-log tier | the server (`NOETL_EHDB_EMBEDDED`) | a mirror of the event log, with retention, archive and tail replication |
| chain store | the server | each execution's events linked by `prev_event_id` |

The command bus and the event bus use **separate engines**, each with its own directory and
`fsync` stream, because events run about an order of magnitude hotter than commands and the
binding cost of an engine is `fsync` under its lock (worker `src/event_bus.rs`).

## What is authoritative today

| Data | System of record | EHDB's role |
|---|---|---|
| Commands in flight | EHDB command bus | **authoritative** for delivery; the server's claim (`POST /api/commands/{id}/claim`, a Postgres advisory lock) is the real gate |
| The event log | **PostgreSQL** `noetl.event`: every event is written with `INSERT INTO noetl.event` (server `src/db/queries/event.rs`) | carries every event on the event bus; the server's embedded tier holds a **mirror** written from the event-write chokepoint (`src/handlers/ehdb_eventlog_mirror.rs`) and checked by parity comparators (`/api/ehdb/parity/*`) |
| Projections (execution state) | PostgreSQL; an orchestrator rebuild reads `postgres` unless `NOETL_EHDB_PROJECTION_READ_SOURCE` is `verify`, `tier` or `wal` (`src/handlers/ehdb_projection_read.rs`) | shadow mirror and parity checks |
| Catalog | PostgreSQL `noetl.catalog` | an EHDB catalog log written alongside, in shadow |

So the answer to "where is the truth about this execution?" is PostgreSQL. Making EHDB the
authoritative state store is a design in progress (ai-meta RFC #355, the
execution-partitioned event store), not the current state.

:::note[Event ingest]
With `NOETL_EVENT_INGEST_PUBLISH_ONLY=true` the server publishes events to the event bus
instead of inserting them, and the first materializer group (`noetl_materializer`) is the
only writer of `noetl.event`. The code default is `false`, in which case the server inserts
directly.
:::

## Four engines, by scope

EHDB's normative scope ([`docs/SCOPE.md`](https://github.com/noetl/ehdb/blob/main/docs/SCOPE.md),
noetl/ehdb#320) is four engines:

| Engine | Role |
|---|---|
| event log | append-only, single writer per shard, a total `global_sequence` order |
| projection | every read model, including analytical views and bounded vector retrieval |
| KV | keyed lookup |
| object | immutable parts in an object store |

A standalone OLAP engine and a standalone ANN/vector engine were **removed** from scope, and
nothing external replaces them. Vector retrieval is exact cosine over bounded,
execution-scoped candidate sets (`ehdb-reference/src/vector.rs`).

## Why NATS was replaced

| Date | What happened |
|---|---|
| 2026-07-15 | Decision: EHDB takes over from NATS (ai-meta `docs/rfc/ehdb-nats-takeover-plan.md`) |
| 2026-07-27 | Third flip succeeds: EHDB is the production command bus (server v3.58.1, worker v5.81.1) |
| 2026-08-01 | NATS deleted from the platform (server v3.60.1, worker v5.88.0) |

Today `NOETL_COMMAND_BUS` is required, has no default, and only EHDB is accepted (server
`src/command_bus.rs`, worker `src/command_bus.rs`). NATS survives only as something playbooks
talk to: the `nats` tool kind and the `subscription` tool's NATS source.

## Reading EHDB

The server exposes a read-only, bounded, platform-only surface under `/api/ehdb/*`
(`/api/ehdb/executions`, `/api/ehdb/executions/{id}/events`, `/api/ehdb/tiers/{tier}`, and the
parity and repair routes), and the CLI wraps it as `noetl ehdb query`. The server never opens
the bus stores itself; raw per-tier reads are relayed to the worker's data-plane query port
(`NOETL_EHDB_WORKER_QUERY_URL`).

## Next

- [Storage and durability](./storage): parts, the manifest, flush postures, blooms and the
  prune floor, writer election and fencing, tail replication, and the chain store.
- [ehgraph](https://github.com/noetl/ehgraph): the topology graph. It borrows EHDB's frame design and stores
  nothing in EHDB.
