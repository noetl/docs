---
sidebar_position: 1
title: Generated DSL reference
description: The NoETL playbook grammar and tool kinds, generated from the code that parses them.
---

# Generated DSL reference

:::info[Generated]
Generated from [noetl/server@2a1468302eaf](https://github.com/noetl/server/tree/2a1468302eafa3e16a5ea32b95e26b6f7f9f5fc6/orchestrate-core/schema) (orchestrate-core 0.3.7). **Do not edit**: change the Rust types and regenerate. Machine-readable copies live on [noetl.ai](https://noetl.ai).
:::

These pages are generated from `noetl-orchestrate-core`, the Rust types the NoETL server parses
playbooks with. The hand-written guides elsewhere in this section explain the concepts; these
pages are the exact, current grammar.

| | |
|---|---|
| apiVersion | `noetl.io/v2` |
| Document kind | `Playbook` |
| orchestrate-core | `0.3.7` |
| Schema digest | `sha256:3fd87eb346d17e5260847c319424a8e327f9a31eeffcf8d2663ceb7f83e90f8e` |
| Source | [noetl/server@2a1468302eaf](https://github.com/noetl/server/commit/2a1468302eafa3e16a5ea32b95e26b6f7f9f5fc6) |

- [Grammar](./grammar): every playbook construct and its fields.
- [Tool kinds](./tool-kinds): every `tool.kind`, whether it is enabled by default, its gate, and whether it is retired.

A running server reports the grammar it actually serves at `GET /api/dsl/version`; compare its
`schema_digest` with the one above. Machine-readable copies: [schema](https://noetl.ai/schema/v2/playbook.schema.json),
[manifest](https://noetl.ai/dsl/manifest.json), [llms.txt](https://noetl.ai/llms.txt).
