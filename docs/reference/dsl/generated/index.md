---
sidebar_position: 1
title: Generated DSL reference
description: The NoETL playbook grammar and tool kinds, generated from the code that parses them.
---

# Generated DSL reference

:::info[Generated]
Generated from [noetl/server@5d1cd6fdbe33](https://github.com/noetl/server/tree/5d1cd6fdbe33a838b6f644b72519dd64b601fc34/orchestrate-core/schema) (orchestrate-core 0.2.1). **Do not edit**: change the Rust types and regenerate. Machine-readable copies live on [noetl.ai](https://noetl.ai).
:::

These pages are generated from `noetl-orchestrate-core`, the Rust types the NoETL server parses
playbooks with. The hand-written guides elsewhere in this section explain the concepts; these
pages are the exact, current grammar.

| | |
|---|---|
| apiVersion | `noetl.io/v2` |
| Document kind | `Playbook` |
| orchestrate-core | `0.2.1` |
| Schema digest | `sha256:ab81656e000b2a222e656d79d27bfd46cc377ccd91b79fd77fab45795e6428ec` |
| Source | [noetl/server@5d1cd6fdbe33](https://github.com/noetl/server/commit/5d1cd6fdbe33a838b6f644b72519dd64b601fc34) |

- [Grammar](./grammar): every playbook construct and its fields.
- [Tool kinds](./tool-kinds): every `tool.kind`, whether it is enabled by default, its gate, and whether it is retired.

A running server reports the grammar it actually serves at `GET /api/dsl/version`; compare its
`schema_digest` with the one above. Machine-readable copies: [schema](https://noetl.ai/schema/v2/playbook.schema.json),
[manifest](https://noetl.ai/dsl/manifest.json), [llms.txt](https://noetl.ai/llms.txt).
