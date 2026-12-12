---
sidebar_position: 5
title: Python Tool
description: Fields, inputs and result for kind python, as the worker runs it today
---

# Python Tool

`kind: python` runs Python code in a `python3` process on the worker. Source:
`noetl-tools/src/tools/python.rs` (4.7.1).

## Example

```yaml
- step: transform
  tool:
    kind: python
    input:
      items: "{{ workload.items }}"
    code: |
      result = {"count": len(items)}
  next:
    arcs:
      - step: end
```

## Fields

| Field | Type | Default | Meaning |
|---|---|---|---|
| `code` | string | | Inline code. |
| `script` | map | | Load the code from elsewhere (see below). Either `code` or `script` is needed. |
| `input` (or `args`) | map | `{}` | Values passed in. Each key becomes a global variable. |
| `env` | map | `{}` | Environment variables for the process, applied last. From noetl-tools 6.3.0 the inherited worker environment is filtered; see [Subprocess environment](/docs/reference/tools/subprocess_environment). |
| `timeout_seconds` | integer | none | Kill the process after this many seconds. |
| `cwd` | string | none | Working directory. |
| `python` | string | `python3` (or `PYTHON_PATH`) | Interpreter. |

`libs` is accepted by the server but not read. Packages must already be installed in the
worker image.

## How the result is produced

The tool takes the first of these that applies:

1. a global named `result`;
2. the return value of `main(**input)` (or `async def main`), when no `result` is set;
3. a top-level `return` statement: the code is wrapped in a function and the returned
   value becomes `result`.

Read it in a later step as `{{ transform.count }}` (or `{{ transform.data.count }}`), or
as `{{ output.data.count }}` in this step's `set:` and `next`.

## Loading code with `script`

```yaml
- step: run_external
  tool:
    kind: python
    script:
      uri: gs://my-bucket/scripts/analyze.py
      source:
        type: gcs
    input:
      dataset: "{{ workload.dataset }}"
  next:
    arcs:
      - step: end
```

`source.type` is `inline` (with `source.code`), `file` (`uri` is a local path on the
worker), `gcs` (`uri` is `gs://…`, read with application default credentials) or `http`
(`source.endpoint`, or `uri`, is fetched; `source.method` defaults to GET). `source.type: gcs`
is how this tool reads a script. It is not `kind: gcs`, which server v4.0.0 rejects
with no direct replacement ([GCS tool](/docs/reference/tools/gcs)).

Retry works as for other tools: put the call in a tool list with `spec.policy.rules`.
