---
sidebar_position: 4
title: Read-only mmap snapshots and tenant isolation
description: Native read-only mmap CSR snapshots (STORE_FORMAT 3), container OS and base images, and measured rootless crun, gVisor, and Firecracker microVM isolation benchmarks.
---

# Read-only mmap snapshots and tenant isolation

Starting with [noetl/ehgraph PR #51](https://github.com/noetl/ehgraph/pull/51) (merged as
`fbc9594`, tagged in [`v0.2.0`](https://github.com/noetl/ehgraph/tree/v0.2.0) `60d3e7a`),
ehgraph supports native **read-only `mmap` CSR snapshots** (`STORE_FORMAT 3`, storing a
prebuilt `graph.csr` alongside immutable Arrow files). Readers open a published snapshot
folder directly via read-only memory mapping with zero write syscalls and no lock on the
snapshot directory, so the same read-only snapshot can be served under rootless containers
(`crun`), gVisor (`runsc`), or Firecracker microVMs.

:::note[Revision scope]
The [ehgraph overview](./) and [Operations](./operations) pages describe the `f200516` server
pin (`STORE_FORMAT 2` on the overview page); an embedded server at `f200516` does not support
format-3 `mmap` snapshots and refuses files newer than format 2. This page documents `STORE_FORMAT 3` read-only `mmap` CSR snapshots
from `ehgraph` PR #51 (`fbc9594`, tagged in `v0.2.0` `60d3e7a`) and the container OS and
tenant isolation measurements from the
[ehgraph wiki](https://github.com/noetl/ehgraph/wiki/Read-Only-Mmap-CSR-Snapshots-and-Multi-Tenant-Architecture/832f7a0f06d92dab8d83a0b24a3fcca8f14cfbb9)
(commit `832f7a0`).
:::

## Read-only mmap CSR snapshots (`STORE_FORMAT 3`)

A format-3 snapshot is a self-contained folder of immutable files (`graph.csr`, Arrow data,
and SHA-256 digests checked on open). Compared with rebuilding the graph from Arrow files on
every open (measured in-process on Linux/amd64, AMD Linux host, PR #51 commit `12bb435`,
Size M snapshot: 100,009 nodes / 999,954 edges, 10 samples per mode and cache state):

- **Fast open and low private memory:** `h-map` (read-only mapped `graph.csr`) opened and
  ran a first 1-hop query in **222.56 ms** p50 warm (**18.3x** faster than the **4,074.45 ms**
  `arrow-rebuild` baseline) and **258.89 ms** p50 cold (**15.9x** faster than **4,108.70 ms**
  cold baseline), using **61.9 MiB** `VmRSS` (**1.3 MiB** private heap `RssAnon`) warm vs
  **3,184.7 MiB** `VmRSS` for `arrow-rebuild`. These are standalone in-process snapshot open
  times, separate from the containerized and microVM isolation runs below.
- **Zero-downtime reload:** Swapping from snapshot A to snapshot B in `h-map` mode took
  **0.24 µs** p50 on Linux/amd64 (20 iterations), with the previous snapshot's memory-budget
  reservation released on every reload.
- **Read-only mount verification:** `./scripts/ro-mount-check.sh` passed on the AMD Linux
  host in both the mapped case (13 read-only opens of a format-3 bundle on a read-only mount,
  answers equal, bundle metadata byte-identical) and the fallback case (format-3 and
  manifest-listed format-2 snapshots opened while a live writer committed), with `strace`
  recording **zero write syscalls** under the bundle or data directory. `fs-verity` was not
  exercised because the test host lacked `fs-verity` support.

## Host OS and container base images

### Host OS

**Linux** (`x86_64` or `arm64`) with snapshot folders stored on local NVMe (`ext4`, `XFS`, or
`btrfs`) is the target host OS for fast tenant warm-up:

- zero-copy read-only `mmap` of `graph.csr`;
- one shared OS page cache across containers on the host, so containers mapping the same
  snapshot files share file-backed pages;
- `posix_fadvise` to drop cached pages (used for the cold-cache measurements);
- read-only bind mounts (`:ro`) for each tenant's snapshot folder;
- optional kernel `fs-verity` where the host filesystem supports it.

### Container base images

| Image | Location in `noetl/ehgraph` | Base image | Notes |
|---|---|---|---|
| Tenant container PoC | `poc/tenant-container/Dockerfile` | `python:3.13-slim` | PoC image opening LadybugDB (`graph.lbdb`) with DuckDB and Polars — not ehgraph's native `graph.csr` reader; its Dockerfile run header documents `--read-only --tmpfs /tmp` and creates non-root user `tenant` (UID 10001). |
| `ehgraph-server` | Root `Dockerfile` | `debian:bookworm-slim` (build stage `rust:1.99.1-bookworm`) | Current native Rust server image. |
| Recommended production base for native Rust tenant readers | Not yet built in repo | `gcr.io/distroless/cc-debian12:nonroot` (glibc) or `scratch` (static musl binary) | Minimal attack surface, no shell, non-root, no interpreter start-up overhead. A recommendation; not yet built or measured for ehgraph. |

## Tenant isolation tiers

```mermaid
flowchart TB
    subgraph HOST["Linux host (NVMe): shared OS page cache holding read-only tenant snapshots"]
        direction LR
        PC["Host page cache:<br/>tenant S / M / L snapshot files"]
    end
    subgraph T1["Tier 1: rootless Podman / containerd (crun)"]
        direction TB
        A1["Tenant container<br/>distroless / scratch image"] --> A2["Shared host kernel"]
    end
    subgraph T2["Tier 2: gVisor (runsc)"]
        direction TB
        B1["Tenant container<br/>same OCI image"] --> B2["gVisor user-space kernel<br/>intercepts guest syscalls"] --> B3["Small set of host syscalls"]
    end
    subgraph T3["Tier 3: Firecracker microVM"]
        direction TB
        C1["Tenant guest<br/>minimal Linux guest kernel + rootfs"] --> C2["KVM hardware virtualization"]
    end
    PC -. "read-only mmap, :ro bind mount" .-> A1
    PC -. "read-only files via gVisor file access" .-> B1
    PC -. "read-only virtio-blk drive" .-> C1
```

The diagram shows the recommended target layout (`distroless`/`scratch` images for containers;
read-only `virtio-blk` snapshot drive for Firecracker). The measured container runs below
used `ubuntu:26.04`, and the Firecracker runs attached a read-only `virtio-blk` drive.

| Isolation tier | Runtime boundary | Direct host kernel access? | Read-only snapshot page cache | Start-up / recycle profile | Best fit |
|---|---|---|---|---|---|
| **Rootless Podman / containerd (`crun`)** (`--read-only`, `--cap-drop ALL`, `--security-opt no-new-privileges`, cgroups v2, `:ro` bind mount) | Linux namespaces, cgroups, seccomp, user namespaces | Yes (shared host kernel) | Shared host page cache across containers | Lowest start-up and memory overhead when tenants share read-only pages | Fastest recycle and lowest memory overhead when tenants share read-only pages; best for tenants trusted at the kernel level or separated by other controls |
| **gVisor (`runsc`)** | User-space application kernel intercepting guest syscalls | No (gVisor makes a small set of host syscalls) | File access goes through gVisor (9p), limiting direct host page-cache sharing | Low latency overhead, ~3x resident memory vs `crun` | Stronger syscall isolation while keeping standard OCI images and Kubernetes `RuntimeClass` |
| **Firecracker microVMs** | KVM hardware virtualization with a separate minimal Linux guest kernel and rootfs per microVM | No (separate guest kernel per microVM) | Separate guest page cache; snapshots attached as a read-only `virtio-blk` drive | Higher boot time (~0.62–0.66 s p50 to guest init in measured setup); pair with a warm microVM pool | Strongest kernel/hardware boundary for untrusted multi-tenant workloads |

## Measured: gVisor (`runsc`) vs rootless `crun`

Host: AMD Linux host (Linux Mint 22.3, kernel `7.0.0-44-generic` `x86_64`, AMD Ryzen 9
9955HX), rootless Podman 4.9.3, image `ubuntu:26.04` (for `GLIBC_2.39`), gVisor `runsc`
`release-20261221.0`. Container flags: `--network=none --read-only --tmpfs /tmp --cap-drop ALL
--security-opt no-new-privileges`, snapshot mounts `:ro` (rootless gVisor also used
`--runtime-flag=ignore-cgroups`). 10 runs per runtime per cache state on Size M snapshot
(100,009 nodes / 999,954 edges). These containerized runs are separate from the standalone
in-process benchmark in the first section.

### Latency (p50 / p95, ms)

| Measurement | Cache state | Rootless `crun` p50 / p95 (ms) | gVisor `runsc` p50 / p95 (ms) |
|---|---|---:|---:|
| Empty container start (`/bin/true`) | n/a | 78 / 86 | 90 / 96 |
| Full run wall time (start + `csr_open_bench` + `ro_mount_verify` + cleanup) | warm | 641 / 700 | 726.5 / 753 |
| Full run wall time (start + `csr_open_bench` + `ro_mount_verify` + cleanup) | cold | 669 / 682 | 727.5 / 751 |
| Size M `h-map` open | warm | 222.5 / 259.4 | 233.8 / 257.2 |
| Size M `h-map` open | cold | 258.8 / 261.7 | 233.3 / 256.1 |

### Memory after Size M `h-map` open

| Metric | Rootless `crun` warm | Rootless `crun` cold | gVisor `runsc` warm | gVisor `runsc` cold |
|---|---:|---:|---:|---:|
| Resident memory `VmRSS` | 63,224 KiB (~62 MiB) | 62,844 KiB | 200,348 KiB (~196 MiB) | 200,848 KiB |
| Private heap `RssAnon` | 1,292 KiB | 264 KiB | not reported (`null`) | not reported (`null`) |

### Verification and takeaways

- `ro_mount_verify verify-mapped` passed **10/10** in each of the 4 runtime/cache modes
  (**40/40** total), reporting `Mapped{verity:false}`.
- The kernel reported inside the container was `4.19.0-gvisor` under gVisor and
  `7.0.0-44-generic` under `crun`.
- In both runtimes `CapEff=CapBnd=0`, `NoNewPrivs=1`, and writes to `/`, the snapshot, and
  the bundle were denied.
- **Takeaways:** gVisor added ~12 ms to an empty container start and ~11 ms to warm Size M
  `h-map` open, while using ~3x more resident memory (~196 MiB vs ~62 MiB `VmRSS`) because
  snapshot mounts traverse 9p instead of sharing the host `ext4` page cache directly.

## Measured: Firecracker microVMs

Host: same AMD Linux host. Firecracker `v1.19.0`, guest kernel `6.1.188+`, 2 vCPUs, 1024 MiB
configured guest memory. Size M snapshot `snap-45-28` (100,009 nodes / 999,954 edges).
Measured on 2026-12-21, 9:59–10:00 PM PT (10 warm and 10 cold runs); the 10 bare boots came
from an earlier cycle on the same evening without loading the snapshot.

Both the root drive and the snapshot drive were attached read-only and mounted read-only
`ext4` inside the guest. After write-denial checks, the guest mounted a writable `tmpfs` on
`/tmp` so `ro_mount_verify` could create its temporary directory (matching `--tmpfs /tmp` in
the `crun` and gVisor runs), while root and snapshot drives remained read-only.

### Latency (p50 / p95, ms)

| Measurement (p50 / p95, ms) | Bare boot | Firecracker warm | Firecracker cold |
|---|---:|---:|---:|
| Boot to guest init (host time) | 662.8 / 666.4 | 648.0 / 658.5 | 619.4 / 650.4 |
| Full run wall time (host start to `FCGUEST_DONE`; excludes shutdown) | 663.9 / 667.8 | 1,693.3 / 1,744.2 | 1,661.4 / 1,727.9 |
| Size M `h-map` open | — | 245.8 / 258.5 | 442.2 / 487.0 |
| First query (`one_hop`) | — | 1.357 / 1.867 | 0.898 / 1.587 |

Full run wall time is measured from host start until the guest prints `FCGUEST_DONE`, so it
includes microVM boot and guest work (not shutdown) and is separate from snapshot open time.

### Guest memory vs host Firecracker process memory

| Metric | Bare boot | Firecracker warm | Firecracker cold |
|---|---:|---:|---:|
| Guest `VmRSS` after Size M `h-map` open (p50) | — | 61,564 KiB (~60 MiB) | 59,516 KiB |
| Guest `RssAnon` after Size M `h-map` open (p50) | — | 1,288 KiB | 260 KiB |
| Host Firecracker process peak RSS (p50 / p95) | 65,446 / 66,169 KiB | 354,190 / 357,662 KiB | 353,682 / 357,635 KiB |

Guest memory and host process memory are separate measurements and are **not additive**.
Guest `VmRSS` (~58–60 MiB inside the guest) is the reader's resident memory inside the
microVM. Host Firecracker process peak RSS (~354,000 KiB / ~346 MiB when the snapshot is
loaded) is the full microVM process on the host, which includes the VMM process itself and resident pages of the 1024 MiB
guest memory allocation.

### Verification and takeaways

- `ro_mount_verify verify-mapped` passed **10/10 warm** and **10/10 cold**, reporting
  `csr_equals_arrow_rebuild: true`, `queries_compared: 6`, and `Mapped{verity:false}`.
  `fs-verity` was not exercised.
- Writes to `/` were denied **10/10 warm** and **10/10 cold**; writes to the snapshot drive
  were denied **10/10 warm** and **10/10 cold**; all 20 guests completed.
- **Takeaways:** Warm Size M `h-map` open inside Firecracker was 245.8 ms p50 (~23 ms above
  `crun` and ~12 ms above gVisor), while cold open was 442.2 ms p50 (the 10 cold opens fell
  into two groups, roughly 409–433 ms and 451–490 ms). Guest `VmRSS` after open was ~60 MiB,
  while boot to guest init took ~0.62–0.66 s p50.

## Runtime comparison (Size M `h-map` open)

| Runtime | Warm open p50 / p95 (ms) | Cold open p50 / p95 (ms) | Reader `VmRSS` after warm open | Memory notes |
|---|---:|---:|---|---|
| Rootless `crun` | 222.5 / 259.4 | 258.8 / 261.7 | 63,224 KiB (~62 MiB) | Shares host page cache directly (host-side memory not separately measured) |
| gVisor `runsc` | 233.8 / 257.2 | 233.3 / 256.1 | 200,348 KiB (~196 MiB) | ~3x container `VmRSS` vs `crun` (file access via 9p; host-side memory not separately measured) |
| Firecracker microVM | 245.8 / 258.5 | 442.2 / 487.0 | 61,564 KiB (~60 MiB, inside guest) | Host Firecracker process peak RSS is 354,190 KiB p50 (~346 MiB); guest `VmRSS` is included in, not added to, host RSS |

### Choosing an isolation tier

- **Start with rootless containers (`crun`)** on Linux to preserve shared host page-cache
  pages across read-only `mmap` snapshots with the lowest start-up and memory overhead when
  tenants share read-only pages (for tenants trusted at the kernel level or separated by other controls).
- **Move to gVisor (`runsc`)** when tenants run untrusted queries and you want to keep
  standard OCI containers and Kubernetes scheduling, trading ~11 ms of warm open latency and
  ~3x container `VmRSS` for a user-space kernel boundary.
- **Use Firecracker microVMs** when tenants require a KVM hardware virtualization boundary.
  Keep a warm pool of microVMs (to amortize the ~0.62–0.66 s boot-to-init time) and attach
  each tenant's snapshot folder read-only.
- Across all three tiers, tenant data remains an immutable read-only snapshot folder, so
  folder-based backup and restore semantics do not change.
