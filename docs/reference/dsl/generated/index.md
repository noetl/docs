---
sidebar_position: 1
title: Generated DSL reference
description: The NoETL playbook grammar and tool kinds, generated from the code that parses them.
---

# Generated DSL reference

:::info[Generated]
Generated from [noetl/server@99388d1f3227](https://github.com/noetl/server/tree/99388d1f322795f73eab7f97ceb0dfb4b27ebf33/orchestrate-core/schema) (orchestrate-core 0.3.8). **Do not edit**: change the Rust types and regenerate. Machine-readable copies live on [noetl.ai](https://noetl.ai).
:::

These pages are generated from `noetl-orchestrate-core`, the Rust types the NoETL server parses
playbooks with. The hand-written guides elsewhere in this section explain the concepts; these
pages are the exact, current grammar.

| | |
|---|---|
| apiVersion | `noetl.io/v2` |
| Document kind | `Playbook` |
| orchestrate-core | `0.3.8` |
| Schema digest | `sha256:54c6bf05b4d7d69d94ae5a0b9733cc6ff9d8560eca55a23b3208297365eacf9c` |
| Source | [noetl/server@99388d1f3227](https://github.com/noetl/server/commit/99388d1f322795f73eab7f97ceb0dfb4b27ebf33) |

- [Grammar](./grammar): every playbook construct and its fields.
- [Tool kinds](./tool-kinds): every `tool.kind`, whether it is enabled by default, its gate, and whether it is retired.

A running server reports the grammar it actually serves at `GET /api/dsl/version`; compare its
`schema_digest` with the one above. Machine-readable copies: [schema](https://noetl.ai/schema/v2/playbook.schema.json),
[manifest](https://noetl.ai/dsl/manifest.json), [llms.txt](https://noetl.ai/llms.txt).
