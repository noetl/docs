---
sidebar_position: 1
title: Generated DSL reference
description: The NoETL playbook grammar and tool kinds, generated from the code that parses them.
---

# Generated DSL reference

:::info[Generated]
Generated from [noetl/server@b2fec1b90cc3](https://github.com/noetl/server/tree/b2fec1b90cc350a58f17a088c99114607cd161d1/orchestrate-core/schema) (orchestrate-core 0.3.6). **Do not edit**: change the Rust types and regenerate. Machine-readable copies live on [noetl.ai](https://noetl.ai).
:::

These pages are generated from `noetl-orchestrate-core`, the Rust types the NoETL server parses
playbooks with. The hand-written guides elsewhere in this section explain the concepts; these
pages are the exact, current grammar.

| | |
|---|---|
| apiVersion | `noetl.io/v2` |
| Document kind | `Playbook` |
| orchestrate-core | `0.3.6` |
| Schema digest | `sha256:5e47aaf1074911cc1163252a10ac16371ec172be44c25b98320705d3b3b8c911` |
| Source | [noetl/server@b2fec1b90cc3](https://github.com/noetl/server/commit/b2fec1b90cc350a58f17a088c99114607cd161d1) |

- [Grammar](./grammar): every playbook construct and its fields.
- [Tool kinds](./tool-kinds): every `tool.kind`, whether it is enabled by default, its gate, and whether it is retired.

A running server reports the grammar it actually serves at `GET /api/dsl/version`; compare its
`schema_digest` with the one above. Machine-readable copies: [schema](https://noetl.ai/schema/v2/playbook.schema.json),
[manifest](https://noetl.ai/dsl/manifest.json), [llms.txt](https://noetl.ai/llms.txt).
