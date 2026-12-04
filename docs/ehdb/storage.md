---
sidebar_position: 2
title: Storage and durability
description: EHDB's append log, manifest, flush postures, bloom filters, prune floor, writer election, fencing, tail replication and chain store.
---

# Storage and durability

Code facts on this page are from **ehdb v0.15.1** (`crates/ehdb-l0`, `ehdb-core`,
`ehdb-reference`), as pinned by noetl/server v3.165.5 and noetl/worker v6.19.2. Production
facts carry the date of the public record they come from. The long form is
[The NoETL Book, Chapter 13](https://book.noetl.dev/ch13-00-ehdb.html).

## The append log

Nothing is updated in place. A record is written once, and the only deletion is retention
dropping whole old files.

- Appends go to the **active part**, a local file. When it is full it is **sealed**: made
  immutable as an `.eslog` part and uploaded asynchronously to the storage substrate.
- A part seals on any of these (`crates/ehdb-l0/src/part.rs`):

| Trigger | Default |
|---|---|
| size | 8 MiB (`DEFAULT_SEAL_MAX_BYTES`, `src/engine.rs`) |
| record count | 1024 (`DEFAULT_SEAL_MAX_RECORDS`) |
| age | off unless configured: `NOETL_EHDB_SEAL_MAX_AGE_SECS` on the server (`0` is refused), `NOETL_EHDB_SEAL_MAX_AGE_MS` on the worker |

- The records in the active part are the **unsealed tail**; they are only on local disk
  until the part seals.
- The **manifest** is a versioned list of sealed parts plus `reclaimed_through`, the point
  below which retention has dropped data. The engine keeps the 32 most recent manifest
  versions.
- A read merges the active part (in memory, so a writer reads its own writes), the local
  sealed parts and any replica parts, and uses the manifest and bloom filters to skip parts.

### When a write is durable

| Posture | Behaviour | Used for |
|---|---|---|
| `EveryAppend` | `fsync` after every append | the default for the source-of-truth event log |
| group commit | the caller syncs a batch before acknowledging any record in it | the bus writers |
| `Buffered` | `fsync` every N records | derived or metrics tiers only |

### Manifest format changes

Manifest changes go **expand first**: one release teaches readers the new shape, and a later
release switches writers behind an environment variable once every reader runs it. Since
v0.15.1 a reader that meets a well-formed manifest it cannot decode **refuses to open** the
store ([manifest-format compatibility spec](https://github.com/noetl/ehdb/blob/main/docs/spec/manifest-format-compat.md)).

## Bloom filters and the prune floor

Each sealed part carries bloom filters over `execution_id`, per part and per granule
(`crates/ehdb-l0/src/bloom.rs`). "Definitely not here" skips the part.

The **prune floor** is the lowest sequence retention must keep: the minimum over every
execution not yet safe to prune (server `src/services/event_archive.rs`). Because the floor is
found through the blooms, a false positive on an old part pins it.

| Fix | Switch | Code default | Production |
|---|---|---|---|
| floor-exact: confirm the floor holder with an exact read | `NOETL_EHDB_FLOOR_EXACT` (server) | off | armed 2026-11-04 |
| bloom scheme 2: independent SplitMix64 probes, sized by distinct keys | `EHDB_BLOOM_SCHEME` (`2` = new; `1`, unset or any other value = legacy) | legacy | readers in v0.15.0 (2026-11-06), writers armed 2026-11-07 |

Scheme 2 filters cannot be read by an older reader, which is why readers shipped first and
why an unrecognised value falls back to legacy.

## Writer election and fencing

A shard must have one writer.

**Election.** The writer holds a Kubernetes `Lease` named `ehdb-shard-<shard>`
(`ehdb-shard-00000000` for shard 0; `crates/ehdb-reference/src/election.rs`):

| Setting | Default | Variable |
|---|---|---|
| enabled | off | `NOETL_EHDB_ELECTION` |
| lease duration | 15 s | `NOETL_EHDB_ELECTION_LEASE_SECS` |
| renew interval | 5 s | `NOETL_EHDB_ELECTION_RENEW_SECS` |

A restarted pod is a new candidate and waits out the old lease, so failover is about
lease + renew + 1 = 21 s. The **epoch** is the lease's transition count.

**Fence.** `EpochFence` (`crates/ehdb-core/src/fence.rs`) has three modes: `off`, `shadow`
(count what it would refuse) and `enforce` (refuse a durable mutation whose epoch is lower
than the highest accepted). The switch is `NOETL_EHDB_FENCING`, **off by default**, and the
fence is inert without a running election.

:::info[On production]
Read off the writer on 2026-11-16 (ai-meta wiki, Umbrella-EHDB-Primary-Serve): the
`cmdbus-writer` StatefulSet sets `NOETL_EHDB_ELECTION=true` and `NOETL_EHDB_FENCING=enforce`,
`ehdb_engine_fence_active` reads `2` (enforce) on both buses, and the fence's epoch equals the
election's. The election must start before the bus hosts: a late election under `enforce`
refuses every durable write until the lease is acquired.
:::

## Durability: sealed parts and the unsealed tail

- **Sealed parts** are immutable, so EHDB copies each one to N places without consensus.
  The server's event-log store has had an off-box object-storage replica on production since
  2026-10-10.
- **The unsealed tail** is lost with its disk unless **tail replication** copies it off the
  node on a timer. It exists only in the server's embedded store
  (`src/handlers/ehdb_embedded.rs`):

| Setting | Default | Variable |
|---|---|---|
| tail replication | off | `NOETL_EHDB_TAIL_REPLICATION` |
| tick | 15 s | `NOETL_EHDB_TAIL_REPLICATION_TICK_SECS` |
| clean up replicated tail objects | on | `NOETL_EHDB_TAIL_CLEANUP` |

Tail replication bounds the loss to the tick; it does not make writes synchronously durable.
The project's own framing is a "bounded-loss consistent prefix of sealed history, not 'no
data loss'".

:::caution[The buses are single-copy]
The command and event buses on the `cmdbus-writer` use the local filesystem substrate only
(worker `src/command_bus.rs`). Their sealed parts and their tail sit on one volume: durable
against a process restart, not against losing the disk.
:::

## The chain store

The chain store links each execution's events by `(execution_id, prev_event_id)`, so one
execution's history is read by following links instead of scanning by time
(`crates/ehdb-l0/src/chain.rs`). The server reads from it only when **all three** gates are set
(server `src/db/queries/event_chain.rs`):

| Gate | Off when |
|---|---|
| `NOETL_CHAIN_POPULATE` | unset (allow-list: `1`, `true`, `yes`, `on`) |
| `NOETL_CHAIN_ADVANCE` | unset (same) |
| `NOETL_CHAIN_SOURCE=chain` | any other value, or unset |

All three are off by default. On production they were re-armed on 2026-10-06 after a
rollback on 2026-09-30 (events chained in the wrong order, ai-meta#362, fixed in ehdb v0.4.5).
The comparator that checks the chain against the log can report false divergence when its
log snapshot is behind the store (ai-meta#360, open).

## Delivery on the command bus

The bus hands a command to one worker and waits for an ack; an unacked command is redelivered
after `NOETL_COMMAND_BUS_ACK_WAIT_SECS` (default 30 s). The server's claim is the real gate,
and the worker acks the bus only after the claim succeeds. So a worker that dies **after**
claiming is not redelivered: the execution stays running until an operator sweep
(`NOETL_ORPHAN_SWEEP_ENABLED`, `NOETL_NONCONVERGENCE_SWEEP_ENABLED`, both off by default)
fails it. Neither sweep re-runs the step. See
[The NoETL Book, 10.3](https://book.noetl.dev/ch10-03-bus-and-pools.html).
