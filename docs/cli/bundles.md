---
sidebar_position: 4
title: Bundles, Signing and Capabilities
description: Compile playbooks into .noetl bundles, sign them with ML-DSA-87 publisher keys, set a trust policy, and limit what a bundle may use (noetl cli v9.21.0)
---

# Bundles, Signing and Capabilities

This page describes behavior of **noetl cli v9.21.0** (crate `noetl 9.21.0`, with `noetl-executor 0.26.0`).
Sources are the cli repository's
[bundle-capabilities](https://github.com/noetl/cli/blob/v9.21.0/docs/bundle-capabilities.md),
[signed-bundles](https://github.com/noetl/cli/blob/v9.21.0/docs/signed-bundles.md) and
[plugins](https://github.com/noetl/cli/blob/v9.21.0/docs/plugins.md) pages, checked
against the v9.21.0 source.

A **bundle** is a `.noetl` file made by `noetl compile`. It packs a playbook (or a directory of
playbooks) with a manifest that pins every file by sha256. Release v9.19.0 added serving
and subscribing from bundles and plugins; v9.21.0 added signing and capability checks.

| Release | What it added |
|---|---|
| [v9.19.0](https://github.com/noetl/cli/releases/tag/v9.19.0) | `noetl serve` and `noetl subscribe` run compiled bundles; plugins (`plugin://`); the `noetl-wasm-host` crate |
| [v9.21.0](https://github.com/noetl/cli/releases/tag/v9.21.0) | Signed bundles, bundle capability enforcement, local [`kind: wasm`](/docs/cli/wasm) |

## Build, inspect and run a bundle

```bash
noetl compile playbooks/ --entry main.yaml -o app.noetl   # or: noetl compile flow.yaml
noetl bundle inspect app.noetl     # manifest, capabilities, signature status
noetl bundle verify app.noetl      # structure and hashes, then a preflight of every playbook
noetl run app.noetl                # local runtime; app.noetl#<playbook> picks a member
noetl serve --bundle app.noetl --webhooks
noetl subscribe --bundle app.noetl ...   # same flag on subscribe
```

Useful `noetl compile` options:

| Option | Meaning |
|---|---|
| `-o, --output FILE` | Output file (default `<name>-<version>.noetl` in the current directory) |
| `--entry` | With a directory input: the entry playbook (a path under it, or a `metadata.name`) |
| `--name`, `--bundle-version` | Bundle name (default: the entry's `metadata.name`) and semver version (default: the entry's `metadata.version`, else `0.1.0`) |
| `--strict` | Treat dialect warnings as errors |
| `--sign KEY` | Sign the bundle with a publisher key (see below) |

A bundle runs on the local runtime only. It is verified first, and its playbooks (including
sub-playbooks) are read from the bundle, never from disk. Verified is not sandboxed:
relative data paths land next to the `.noetl` file.

:::note[A bundle cannot carry `kind: wasm` modules yet]
`noetl compile` refuses a playbook with a `kind: wasm` step ("a bundle does not carry module
files"), and the runner refuses one found in a hand-built bundle. See
[Local kind: wasm](/docs/cli/wasm).
:::

## Signed bundles

A publisher signs a bundle's manifest with an **ML-DSA-87** key (FIPS 204, the scheme NoETL
instance identities use, under its own context string `noetl-bundle/v1`). The manifest pins
every file, so the signature covers the whole bundle. The bundle id is the same signed or
unsigned.

```bash
noetl key new --publisher -o release.key     # mode 0600; must not exist yet; keep it secret
noetl key id release.key                     # np-... : the publisher id
noetl compile flows/ --entry main.yaml -o app.noetl --sign release.key
noetl bundle sign app.noetl --key release.key   # or sign an existing bundle (in place unless -o)
noetl bundle inspect app.noetl                  # signed: np-... (signature valid; trust is checked when it runs)
```

The signature travels inside the bundle as `signature.json` (after `manifest.json`). A bundle
whose signature does not verify is always refused, whatever the policy. A publisher id is
`np-` plus 32 hex characters.

### Trust policy

A trusted-keys file lists one publisher id per line (`#` starts a comment):

```text
# release pipeline
np-0123456789abcdef0123456789abcdef
```

| Setting | Effect |
|---|---|
| none | Any bundle runs; a present signature must verify |
| `--trusted-keys FILE` (or `NOETL_TRUSTED_KEYS=FILE`) | Only bundles signed by a listed publisher run. Unsigned bundles are refused too, otherwise deleting `signature.json` would get around the list |
| `--require-signed` (or `NOETL_REQUIRE_SIGNED=1`) | Says the above explicitly; an error without trusted keys |

- A trusted-keys file that lists no publisher is an error. `--trusted-keys` wins over
  `NOETL_TRUSTED_KEYS`; `--require-signed` and `NOETL_REQUIRE_SIGNED` are OR'd, so either turns the requirement on.
- `--trusted-keys` and `--require-signed` exist on `noetl run`, `noetl serve` and
  `noetl subscribe`. The policy is checked whenever a bundle is mounted (`noetl run x.noetl`,
  `--bundle`, `--plugins-dir`, `dispatch.playbook`, `plugin://`) and by
  `noetl plugin install`.
- **Invalid settings.** `noetl run`, `noetl serve` and `noetl subscribe` stop with an error at startup
  if the trust settings are invalid (an unreadable or empty `NOETL_TRUSTED_KEYS` file, a
  non-boolean `NOETL_REQUIRE_SIGNED`, or `--require-signed` without trusted keys), whether or not a
  bundle is used. `noetl plugin install` has no trust flags: it reads `NOETL_TRUSTED_KEYS` and
  `NOETL_REQUIRE_SIGNED` from the environment, and when they are invalid it refuses every bundle,
  signed or not (fail closed).

Signing proves who published a bundle, not what it may do. Capability enforcement is
separate.

## Capability enforcement

`noetl compile` records in the manifest what a bundle's playbooks use:

- `capabilities.tools`: every tool kind.
- `capabilities.hosts`: every literal host of a `kind: http` `url` and of a `kind: mcp` `endpoint` (or
  `url`) URL. A templated or host-less URL records `*`.

`noetl bundle inspect` shows both. When a playbook runs from a bundle, each step is checked on the
host side against that declaration: its tool kind, and for `kind: http` and for `kind: mcp` with
an `endpoint` URL, the URL's host after templates are rendered.

| Mode | Default for | Effect |
|---|---|---|
| `enforce` | `noetl serve`, `noetl subscribe` | Refuse the step: `capability denied: ...` |
| `warn` | `noetl run` | Print each problem once per bundle (up to 1024 per process), then run |
| `off` | | No checks |

Choose a mode with `--capabilities off|warn|enforce` or `NOETL_BUNDLE_CAPABILITIES`. The
flag wins over the variable, and the variable wins over the command's default. When the
effective mode differs from the default, or extra tools or hosts are allowed, the command
prints one line at startup saying where the setting came from. An invalid
`NOETL_BUNDLE_CAPABILITIES` stops `run`, `exec`, `serve` and `subscribe` with an error (unless
`--capabilities` is given, which ignores the variable).

To widen a bundle without rebuilding it, pass `--allow-tool KIND` and `--allow-host HOST` (both
repeatable):

- `--allow-tool` must be a known tool kind.
- `--allow-host` must be a bare host name or IP address (no scheme, port, userinfo or path),
  or `*` for every host. It is normalized like URLs are (lowercase, punycode, IPv6 in
  brackets, no trailing dot).

### Limits: this is not a network sandbox

- **Redirects.** Only the rendered URL is checked. The http tool follows redirects, so a
  declared host can redirect anywhere.
- **`mcp` steps without an endpoint.** A step with only a `server:` name, or an empty endpoint,
  resolves to `NOETL_MCP_<SERVER>_ENDPOINT` or `NOETL_MCP_URL` where it runs. That URL is not
  host-checked. Any other endpoint is checked; one that does not parse as a URL needs `*`.
- **Ports and schemes** are not part of a host entry: declaring `localhost` allows every port on it.
- **Other network access is gated only by tool kind.** Once `agent`, `provider`, `subscription`,
  `postgres`, `auth`, `sink`, `duckdb` or `rhai` is declared, its endpoints, brokers,
  connections and SQL are not host-checked. `shell` can do anything the process can.
- **Plugins** run with their own manifest's capabilities, which the calling bundle's
  manifest does not list. Review the plugins installed where the bundle runs.
- **Loose YAML** (not from a bundle) is never checked. A manifest host `*` allows any host.
- **Not recorded:** credential aliases, filesystem paths and environment variables.

### Upgrading from noetl 9.20 or older

Before 9.21, `noetl compile` recorded hosts only for `kind: http`. A bundle built with 9.20 or
older that has a `kind: mcp` step with a literal `endpoint:` declares no host for it, so
`noetl serve` and `noetl subscribe` (which enforce by default) refuse that step, and the error
names the noetl version that built the bundle. Recompile such bundles with 9.21 or newer (and
re-sign them), or pass `--allow-host <host>` or `--capabilities warn` until you do.

## Plugins: bundles found by name

A plugin is a compiled bundle that other playbooks call by name and version range instead of
by path.

```bash
noetl compile orders/ --entry sync.yaml --name orders --bundle-version 1.2.0 -o orders-1.2.0.noetl
noetl plugin install orders-1.2.0.noetl     # or an https:// URL, or gs://bucket/object
noetl plugin list
noetl plugin remove orders@1.2.0            # or "orders" for every version
```

`install` verifies the bundle, then files it as
`~/.noetl/plugins/<name>/<version>/<name>-<version>.noetl` (set `NOETL_PLUGIN_HOME` to use another
directory). The version must be semver. Different contents under an installed version are
refused unless you pass `--force`. Plain `http://` is refused; `gs://` objects are read with
`gcloud storage cat` and your own gcloud credentials.

Call one from a playbook, or from the command line:

```yaml
- step: sync
  tool:
    kind: playbook
    path: plugin://orders@^1          # the bundle's entry; plugin://orders@^1#refund picks a member
    input: { since: "{{ workload.since }}" }
    return_result: true
```

```bash
noetl run plugin://orders@^1#refund      # local runtime
```

The range is a Cargo-style semver requirement (`^1`, `~1.2`, `>=1.4, <2`, a bare `1.2.3` meaning
`^1.2.3`, or no `@` for any release). The highest matching version wins. Plugins are searched in
`--plugins-dir`, then `NOETL_PLUGIN_PATH` (a `:`-separated list), then `~/.noetl/plugins`.
The first resolution is pinned for the life of the process, so a long-running `noetl serve`
does not switch versions under running work: installing a newer version takes a restart.
Plugins are resolved by the local runtime only; a playbook with a `plugin://` child submitted to
the distributed runtime fails on the worker. `noetl compile` does not carry plugins into a bundle,
so install them where the bundle runs. Signing and capability checks apply to plugins as to
any other bundle.

## See also

- [Local kind: wasm](/docs/cli/wasm)
- [Pub/Sub push webhooks](/docs/cli/pubsub-push-webhooks)
- [CLI reference](/docs/cli/usage)
