---
sidebar_position: 14
sidebar_label: Subprocess environment
title: Tool subprocess environment
description: Which worker environment variables shell, python and agent (claude-code) child processes inherit, from noetl-tools 6.3.0
---

# Tool subprocess environment

The `shell`, `python` and `agent` (`framework: claude-code`) tools start child
processes. From **noetl-tools 6.3.0**
([noetl/tools#139](https://github.com/noetl/tools/pull/139), commit
[`61eb1b0`](https://github.com/noetl/tools/commit/61eb1b0d8fa7477caf5d6171aed9e3cb46ef568f),
finding F6 of noetl/noetl#84) those children no longer inherit the worker's full
environment. The environment they inherit *implicitly* is filtered, so worker
credentials are not handed to playbook code (`printenv`, `os.environ`, ...).

noetl/worker reaches this behaviour at **v7.0.7**, which pins `noetl-tools = "=6.4.0"`
(v7.0.6 still pins `=6.1.3`). The filter is on by default and no setting turns it off;
`NOETL_SUBPROCESS_ENV_MODE` only chooses between the default deny-list mode and the stricter `allowlist`.

Source: [`src/subprocess_env.rs`](https://github.com/noetl/tools/blob/main/src/subprocess_env.rs)
and [`docs/subprocess-environment.md`](https://github.com/noetl/tools/blob/main/docs/subprocess-environment.md)
in noetl/tools.

:::warning[This filters inheritance only. It is not an isolation boundary.]
A child that runs as the same UID as the worker can still read the worker's original
environment through `/proc/<ppid>/environ` (Linux) or `ps eww <ppid>` (macOS), and can
read secret files such as the target of `NOETL_INTERNAL_API_TOKEN_FILE`. Mitigations are
worker-side: `prctl(PR_SET_DUMPABLE, 0)`, running tool children under a separate UID,
and restrictive permissions on secret files. See
[Worker secret handling](/docs/operations/configuration#worker-secret-handling) for what
noetl/worker v7.0.7 does about its own internal token.
:::

## How the child environment is built

1. Start empty (`env_clear()`).
2. Add the worker environment, filtered as described below (`filtered_process_env()`).
3. Tool-specific changes: the claude-code agent also removes `ANTHROPIC_API_KEY` and
   `ANTHROPIC_AUTH_TOKEN` (unchanged behaviour).
4. Apply the step's own `env:` entries **last**.

A step's `env:` is explicit playbook intent. It works as before and may set any name,
including a hard-denied one. The filter only governs what is inherited from the worker.

## `NOETL_SUBPROCESS_ENV_MODE`

Set on the worker, or wherever the tools run: noetl CLI v9.21.0 depends on noetl-tools
6.4.0, so a local `noetl` run reads it too.

| Value | Behaviour |
|---|---|
| unset, empty, `inherit-minus-deny` or `inherit_minus_deny` (trimmed, any case) | **Default.** Inherit the worker environment minus the [hard-deny list](#hard-deny-list). |
| `allowlist` | Inherit only the [baseline allowlist](#baseline-allowlist) plus `NOETL_SUBPROCESS_ENV_PASSTHROUGH`, then remove the hard-deny list. |
| anything else | A warning is logged once per process, and every spawn **fails closed** to `allowlist`. |

:::caution[Breaking for hard-denied names, even in the default mode]
A `shell` or `python` step that read a hard-denied name straight from the inherited
environment now sees it unset. That includes every name listed in
`NOETL_KEYCHAIN_ENV_VARS`, for example `NOETL_FLIGHT_BEARER_TOKEN`, which a step could
previously read as `$NOETL_FLIGHT_BEARER_TOKEN`. A step that needs such a value must get it
through an explicit step `env:` entry filled from the keychain or a secret template.
:::

## `NOETL_SUBPROCESS_ENV_PASSTHROUGH`

A comma- and/or whitespace-separated list of extra names admitted in `allowlist` mode,
for example `GOOGLE_APPLICATION_CREDENTIALS, VIRTUAL_ENV`. Empty entries are ignored. It
has no effect in the default mode and can never re-admit a hard-denied name.

## Hard-deny list

Removed from the inherited environment in **every** mode. Deny always wins over the
passthrough list.

- names starting with `NOETL_INTERNAL_API_TOKEN` (this covers `NOETL_INTERNAL_API_TOKEN_FILE`)
- names starting with `NATS_`
- `NOETL_SERVER_URL`
- names starting with `NOETL_TLS_CLIENT_`
- `NOETL_KEYCHAIN_ENV_VARS` and every name listed in its value (comma- and/or
  whitespace-separated)
- the control variables `NOETL_SUBPROCESS_ENV_MODE` and `NOETL_SUBPROCESS_ENV_PASSTHROUGH`

The deny check is case-insensitive on every platform (`nats_url` is denied too).
Allowlist and passthrough matching is exact-case on Unix and case-insensitive on Windows.

The list covers **worker credentials only**. Other secrets that can appear when tools run
in a combined server and worker environment (a local CLI run, an all-in-one dev pod),
such as `NOETL_NATS_URL`, `NOETL_ENCRYPTION_KEY` or `POSTGRES_PASSWORD`, are removed
only in `allowlist` mode. `GOOGLE_APPLICATION_CREDENTIALS`, `AWS_*` and other cloud
credentials are not hard-denied either, because existing playbooks rely on them. Use
`allowlist` mode to stop inheriting them.

`NOETL_SERVER_URL` is denied to reduce exposure, not to hide the server: python steps
still receive `ctx.server_url` on stdin.

## Baseline allowlist

Used only in `allowlist` mode: `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `TERM`,
`LANG`, `LC_*`, `TZ`, `TMPDIR`, `TMP`, `TEMP`, `PWD`, `XDG_*`, `SSL_CERT_FILE`,
`SSL_CERT_DIR`, `REQUESTS_CA_BUNDLE`, `CURL_CA_BUNDLE`, `HTTP_PROXY`, `HTTPS_PROXY`,
`NO_PROXY`, `ALL_PROXY` (and lower-case `http_proxy`, `https_proxy`, `no_proxy`,
`all_proxy`). On Windows it adds `SYSTEMROOT`, `COMSPEC`, `PATHEXT`, `WINDIR`,
`USERPROFILE`, `APPDATA`, `LOCALAPPDATA`, `PROGRAMDATA`, `SYSTEMDRIVE`,
`PROGRAMFILES`, `USERNAME`, `HOMEDRIVE`, `HOMEPATH` and `NUMBER_OF_PROCESSORS`.

Everything else, including `VIRTUAL_ENV` and cloud credentials, must be listed in the
passthrough if a step needs it. Common candidates:

- `NODE_EXTRA_CA_CERTS`: claude-code is a Node app and ignores `SSL_CERT_FILE`.
- `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_OAUTH_TOKEN`: the usual claude-code login on a
  headless pod. Without it, a pod-based login fails in `allowlist` mode.
- `LD_LIBRARY_PATH`: for Python installed outside the standard locations.

The claude-code agent step has no `env:` block, so a hard-denied name (including anything
in `NOETL_KEYCHAIN_ENV_VARS`) can **never** reach claude-code or the MCP servers it starts.
Do not list a variable claude-code needs, such as `CLAUDE_CODE_OAUTH_TOKEN`, in
`NOETL_KEYCHAIN_ENV_VARS`.

## Example

```yaml
# worker environment
NOETL_SUBPROCESS_ENV_MODE: allowlist
NOETL_SUBPROCESS_ENV_PASSTHROUGH: "GOOGLE_APPLICATION_CREDENTIALS, VIRTUAL_ENV"
```

```yaml
- step: export
  tool:
    kind: shell
    command: ./export.sh
    env:
      API_TOKEN: "{{ keychain.export_api.token }}"   # explicit, applied last
```

## See also

- [Python tool](/docs/reference/tools/python)
- [Agent tool](/docs/reference/tools/agent)
- [Shell tool](/docs/features/tools/shell)
- [Configuration: Worker](/docs/operations/configuration#worker)
