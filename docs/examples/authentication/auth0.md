---
sidebar_position: 1
title: Auth0 Integration
description: Authenticate users with Auth0 OAuth
---

# Auth0 Integration Example

This example demonstrates integrating Auth0 authentication with NoETL for user session management.

:::tip[Working Examples]
Complete OAuth playbooks are available in the repository:
- [tests/fixtures/playbooks/oauth/](https://github.com/noetl/noetl/tree/master/tests/fixtures/playbooks/oauth) - Google OAuth, GCS, Secret Manager
- [tests/fixtures/playbooks/api_integration/](https://github.com/noetl/noetl/tree/master/tests/fixtures/playbooks/api_integration) - Auth0 integration
:::

## Overview

The Auth0 integration implements OAuth Implicit Flow for browser-based authentication with NATS K/V session caching for fast lookups:

### Authentication Flow

1. User clicks "Sign In with Auth0"
2. Auth0 redirects back with JWT token
3. NoETL `auth0_login` playbook validates token
4. Playbook creates user/session in PostgreSQL (source of truth)
5. Playbook caches session in NATS K/V (`sessions` bucket)
6. Session token returned for subsequent API calls

### Session Validation (Subsequent Requests)

```
Gateway Request → Check NATS K/V → Cache Hit? → Use cached session (sub-ms)
                                 → Cache Miss? → Call playbook → Refresh cache
```

**Benefits:**
- Sub-millisecond session lookups from NATS K/V
- Reduced load on NoETL server and PostgreSQL
- PostgreSQL remains source of truth
- Automatic cache refresh via playbooks

## Prerequisites

- Auth0 application configured
- PostgreSQL database with auth schema
- NATS server with JetStream enabled
- NoETL server running

## Database Schema

First, provision the authentication schema. The examples on this page use the playbook
format the server accepts today (`noetl.io/v2`, a `start` step, a `tool` on every step,
`next.arcs`). `pg_demo` is a credential of type `postgres`.

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: provision_auth_schema
  path: api_integration/auth0/provision_auth_schema

workflow:
  - step: start
    tool:
      kind: postgres
      auth: pg_demo
      query: |
        CREATE SCHEMA IF NOT EXISTS auth;

        CREATE TABLE IF NOT EXISTS auth.users (
          id SERIAL PRIMARY KEY,
          user_id VARCHAR(255) UNIQUE NOT NULL,
          email VARCHAR(255) UNIQUE,
          auth0_id VARCHAR(255) UNIQUE NOT NULL,
          name VARCHAR(255),
          is_active BOOLEAN DEFAULT true,
          created_at TIMESTAMP DEFAULT NOW(),
          updated_at TIMESTAMP DEFAULT NOW()
        );

        CREATE TABLE IF NOT EXISTS auth.sessions (
          id SERIAL PRIMARY KEY,
          session_token VARCHAR(255) UNIQUE NOT NULL,
          user_id VARCHAR(255) REFERENCES auth.users(user_id),
          created_at TIMESTAMP DEFAULT NOW(),
          expires_at TIMESTAMP DEFAULT NOW() + INTERVAL '24 hours',
          is_valid BOOLEAN DEFAULT true
        );
    next:
      arcs:
        - step: end

  - step: end
    tool:
      kind: noop
```

## Login Playbook

The main authentication playbook. Values flow through `set:` into `ctx`, and a later step
reads an earlier step's result by name (`create_session.rows[0]`). User input goes to
Postgres through `params`, not by pasting it into the SQL.

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: auth0_login
  path: api_integration/auth0/auth0_login

workload:
  auth0_token: ""  # JWT from the Auth0 callback
  client_ip: "127.0.0.1"

workflow:
  - step: start
    desc: Decode the JWT payload (no signature check in this example)
    tool:
      kind: python
      input:
        token: "{{ workload.auth0_token }}"
      code: |
        import base64
        import json

        def main(token):
            parts = token.split('.')
            if len(parts) != 3:
                return {"valid": False, "error": "Invalid JWT format"}
            payload = parts[1] + '=' * (-len(parts[1]) % 4)
            decoded = json.loads(base64.urlsafe_b64decode(payload))
            return {
                "valid": bool(decoded.get("sub")),
                "sub": decoded.get("sub"),
                "email": decoded.get("email"),
                "name": decoded.get("name"),
            }
    set:
      ctx.auth0_id: "{{ output.sub }}"
      ctx.email: "{{ output.email }}"
      ctx.name: "{{ output.name }}"
    next:
      spec: { mode: exclusive }
      arcs:
        - step: upsert_user
          when: "{{ output.valid }}"
        - step: auth_failed

  - step: upsert_user
    tool:
      kind: postgres
      auth: pg_demo
      # A WITH … SELECT returns rows; a bare INSERT … RETURNING returns only affected_rows.
      query: |
        WITH u AS (
          INSERT INTO auth.users (user_id, email, auth0_id, name)
          VALUES ($1, $2, $1, $3)
          ON CONFLICT (auth0_id) DO UPDATE SET
            email = EXCLUDED.email, name = EXCLUDED.name, updated_at = NOW()
          RETURNING user_id
        )
        SELECT user_id FROM u
      params: ["{{ ctx.auth0_id }}", "{{ ctx.email }}", "{{ ctx.name }}"]
    set:
      ctx.user_id: "{{ output.rows[0].user_id }}"
    next:
      arcs:
        - step: create_session

  - step: create_session
    tool:
      kind: postgres
      auth: pg_demo
      query: |
        WITH s AS (
          INSERT INTO auth.sessions (session_token, user_id)
          VALUES (md5(random()::text || clock_timestamp()::text), $1)
          RETURNING session_token
        )
        SELECT session_token FROM s
      params: ["{{ ctx.user_id }}"]
    next:
      arcs:
        - step: success

  - step: success
    tool:
      kind: python
      input:
        session_token: "{{ create_session.rows[0].session_token }}"
        user_id: "{{ ctx.user_id }}"
        email: "{{ ctx.email }}"
      code: |
        result = {
            "status": "success",
            "session_token": session_token,
            "user_id": user_id,
            "email": email,
        }
    next:
      arcs:
        - step: end

  - step: auth_failed
    tool:
      kind: python
      code: |
        result = {"status": "error", "message": "Authentication failed"}
    next:
      arcs:
        - step: end

  - step: end
    tool:
      kind: noop
```

## Session Validation

Validate session tokens for protected routes:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: auth0_validate_session
  path: api_integration/auth0/auth0_validate_session

workload:
  session_token: ""

workflow:
  - step: start
    tool:
      kind: postgres
      auth: pg_demo
      query: |
        SELECT s.session_token, s.user_id, u.email, u.name
        FROM auth.sessions s
        JOIN auth.users u ON s.user_id = u.user_id
        WHERE s.session_token = $1
          AND s.is_valid = true
          AND s.expires_at > NOW()
      params: ["{{ workload.session_token }}"]
    next:
      spec: { mode: exclusive }
      arcs:
        - step: valid_session
          when: "{{ output.row_count > 0 }}"
        - step: invalid_session

  - step: valid_session
    tool:
      kind: python
      input:
        user: "{{ start.rows[0] }}"
      code: |
        result = {
            "status": "valid",
            "user_id": user.get("user_id"),
            "email": user.get("email"),
            "name": user.get("name"),
        }
    next:
      arcs:
        - step: end

  - step: invalid_session
    tool:
      kind: python
      code: |
        result = {"status": "invalid", "message": "Session expired or invalid"}
    next:
      arcs:
        - step: end

  - step: end
    tool:
      kind: noop
```

## Frontend Integration

Example JavaScript for handling Auth0 callback:

```javascript
// Handle Auth0 callback
const hashParams = new URLSearchParams(window.location.hash.substring(1));
const idToken = hashParams.get('id_token');

if (idToken) {
    // Call NoETL playbook
    const response = await fetch('/api/execute', {
        method: 'POST',
        headers: {'Content-Type': 'application/json'},
        body: JSON.stringify({
            path: 'api_integration/auth0/auth0_login',
            payload: {
                auth0_token: idToken,
                client_ip: '127.0.0.1'
            }
        })
    });
    
    const result = await response.json();
    if (result.status === 'success') {
        localStorage.setItem('session_token', result.session_token);
        window.location.href = '/dashboard.html';
    }
}
```

## Testing

```bash
# 1. Register the playbooks
noetl register playbook --file tests/fixtures/playbooks/api_integration/auth0/provision_auth_schema.yaml

# 2. Execute locally to provision schema
noetl run tests/fixtures/playbooks/api_integration/auth0/provision_auth_schema.yaml -v

# 3. Test login flow with a mock token
curl -X POST http://localhost:8082/api/execute \
  -H 'Content-Type: application/json' \
  -d '{
    "path": "api_integration/auth0/auth0_login",
    "payload": {
      "auth0_token": "eyJ...",
      "client_ip": "127.0.0.1"
    }
  }'

# 4. Validate session
curl -X POST http://localhost:8082/api/execute \
  -H 'Content-Type: application/json' \
  -d '{
    "path": "api_integration/auth0/auth0_validate_session",
    "payload": {
      "session_token": "abc123..."
    }
  }'
```

## NATS K/V Session Cache

The auth0 playbooks cache sessions in NATS K/V for fast gateway lookups:

```json
{
  "session_token": "abc123...",
  "user_id": 42,
  "email": "user@example.com",
  "display_name": "User Name",
  "expires_at": "2026-01-15T10:00:00Z",
  "is_active": true
}
```

### Required Credentials

1. **PostgreSQL** (`pg_auth`): Source of truth for user/session data
2. **NATS** (`nats_credential`): K/V store for session caching

```bash
# Register NATS credential
noetl register credential -f tests/fixtures/credentials/nats_credential.json
```

## See Also

- [Gateway Authentication](/docs/gateway/auth0-setup) - Complete gateway setup
- [NATS Tool](/docs/reference/tools/nats) - K/V, Object Store, JetStream operations
- [Authentication Reference](/docs/reference/auth_and_keychain_reference)
- [PostgreSQL Tool](/docs/reference/tools/postgres)
- [Python Tool](/docs/reference/tools/python)
