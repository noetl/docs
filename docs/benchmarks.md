---
title: Benchmarks
sidebar_label: Benchmarks
description: Benchmark and performance results for every NoETL component, tracked per component and release version.
---

# Benchmarks

Benchmark and performance results for every NoETL component are published in the public [noetl/benchmarks](https://github.com/noetl/benchmarks) repository. The [README](https://github.com/noetl/benchmarks/blob/main/README.md) is the entry point for the data set. This page describes what is tracked and how the history is kept. The measured values themselves stay in the repository.

## What is tracked

Results are recorded per component and per release version. The tracked measurements are:

- Build times
- Cargo metrics
- Test and CI durations
- Container image build time and image size
- Podman and kind performance
- Resource use
- Throughput and latency for HDB ([ehdb](https://github.com/noetl/ehdb)) and HGraph ([ehgraph](https://github.com/noetl/ehgraph))

Component behavior is described on the [Architecture](/docs/getting-started/architecture) page. This page covers only the published measurements.

## How results are organized

Results are grouped by component. On the `main` branch, each component has its own directory:

```text
https://github.com/noetl/benchmarks/tree/main/components/<component>
```

Inside a component directory, rows are recorded against the release version they measure. A later release adds rows for that version. Earlier versions remain in the history.

| Component | Results |
|-----------|---------|
| HDB (ehdb) | [components/ehdb](https://github.com/noetl/benchmarks/tree/main/components/ehdb) |
| HGraph (ehgraph) | [components/ehgraph](https://github.com/noetl/benchmarks/tree/main/components/ehgraph) |
| Server | [components/server](https://github.com/noetl/benchmarks/tree/main/components/server) |
| Worker | [components/worker](https://github.com/noetl/benchmarks/tree/main/components/worker) |
| CLI | [components/cli](https://github.com/noetl/benchmarks/tree/main/components/cli) |
| Gateway | [components/gateway](https://github.com/noetl/benchmarks/tree/main/components/gateway) |

Other NoETL components use the same `components/<component>` path.

## Provenance

The history is append-only, and every row carries the provenance of the run:

- Commit SHA the result was measured against
- Release version
- Machine that produced the result
- Command that was run
- CI run URL, when the result came from CI

## Machines

The two architectures are measured on fixed hosts:

- **amd64** numbers come from an AMD Linux build box.
- **arm64** numbers come from an Apple Silicon Mac Studio.

The machine is stored on the row, together with the rest of the provenance.

## Contributing a result

Add a result by appending a new row. Do not edit an existing row.

1. Append the row under the component you measured, recorded against the release version.
2. Include the provenance: commit SHA, version, machine, command, and the CI run URL when the measurement came from CI.
3. Leave every existing row as it was recorded. Do not rewrite or delete it.

The repository [README](https://github.com/noetl/benchmarks/blob/main/README.md) documents the layout and where to append.
