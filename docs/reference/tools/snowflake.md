---
sidebar_position: 8
title: Snowflake Tool
description: Fields and credentials for kind snowflake, as the worker runs it today
---

# Snowflake Tool

`kind: snowflake` runs SQL through the Snowflake SQL REST API. Source:
`noetl-tools/src/tools/snowflake.rs` (4.7.1).

## Example

```yaml
- step: count_orders
  tool:
    kind: snowflake
    auth: sf_prod
    command: "SELECT count(*) AS n FROM orders"
  next:
    arcs:
      - step: end
```

## Fields

| Field | Meaning |
|---|---|
| `command` | One SQL statement. |
| `commands` | A list of statements. |
| `command_b64` (or `commands_b64`) | Base64-encoded SQL. |
| `auth` | Credential alias of type `snowflake`. It fills the connection fields below from `sf_*` keys (or plain keys). |
| `account`, `user` | Required, from the credential or set here. |
| `password`, or `private_key` (+ `private_key_passphrase`, `public_key`) | Password auth, or key-pair (JWT) auth. |
| `warehouse` | Default `COMPUTE_WH`. |
| `database`, `role` | Optional. |
| `schema` | Default `PUBLIC`. |

Fields set on the tool win over the credential's values. `{{ secrets.* }}` is not a
template variable; put credentials in a keychain entry or a credential and use `auth:`.
