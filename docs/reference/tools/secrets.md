---
sidebar_position: 22
sidebar_label: secrets (retired)
title: Secrets tool (retired)
description: kind secrets is retired. Server v4.0.0 rejects it; use a keychain entry.
---

# Secrets tool (retired)

:::warning[Retired in server v4.0.0]
Server v4.0.0 rejects `kind: secrets`. Registration and `/api/dsl/validate` fail with
the message below. There is no override. Source: `ToolKind::retirement()` in
[orchestrate-core/src/playbook.rs](https://github.com/noetl/server/blob/v4.0.0/orchestrate-core/src/playbook.rs)
([v4.0.0](https://github.com/noetl/server/releases/tag/v4.0.0)).

```text
step '<name>' uses tool kind 'secrets', which no worker executes (retired); use a `keychain:` entry.
```
:::

The replacement is a `keychain:` entry on the playbook, not another tool kind. A step
then refers to that entry with `auth:` or `keychain.<name>`.

```yaml
# Before — rejected by server v4.0.0
- step: load_token
  tool:
    kind: secrets
    name: openai_token

# After — keychain is a playbook section
keychain:
  - name: openai_token
    auth: "{{ gcp_auth }}"
    map:
      api_key: "{{ openai_secret_path }}"
```

`provider` (`gcp`, `aws`, `azure`, `vault`, `k8s`) is the field the server uses when an
entry is resolved from a secret backend. `{{ secrets.* }}` is not a template variable.

## See also

- [Authentication and keychain](/docs/reference/auth_and_keychain_reference)
- [Tools overview](/docs/reference/tools/)
