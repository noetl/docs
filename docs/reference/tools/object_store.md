---
sidebar_position: 15
sidebar_label: object_store (local CLI)
title: Object Store Tool (Local CLI)
description: Native GCS and S3-compatible bucket and object operations (kind object_store) for the local CLI runtime (noetl/cli v9.28.0, noetl-tools 6.7.0).
---

# Object Store Tool (Local CLI)

`kind: object_store` runs bucket and object operations against Google Cloud Storage
(`provider: gcs`) and S3-compatible stores such as AWS S3, MinIO, and RustFS
(`provider: s3`). One tool kind, an explicit `provider`, and eight canonical
operations.

Source: `noetl-tools/src/tools/object_store/`
([noetl/tools v6.7.0](https://github.com/noetl/tools/releases/tag/v6.7.0)), wired into
the local CLI runtime in
[noetl/cli v9.28.0](https://github.com/noetl/cli/releases/tag/v9.28.0).

:::note[Local CLI runtime only]
`kind: object_store` runs in the **local CLI runtime** (`noetl run ... -r local`)
only. `noetl/server` does not admit it and `noetl/worker` does not register it:

- `noetl dsl validate --runtime distributed` reports `kind: object_store` as an error.
- `noetl dsl validate --runtime local` validates literal `object_store` keys, `auth:`
  fields, and provider/operation compatibility (errors even without `--strict`;
  templated values are checked at run time). Adding `--strict` additionally turns
  dialect warnings into errors.

This tool is unrelated to NATS JetStream object-store operations on
[`kind: nats`](/docs/reference/tools/nats) and does not use the Rust `object_store`
crate.
:::

## Quick example

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: upload_report
workload:
  day: "2026-12-27"
workflow:
  - step: start
    tool:
      kind: object_store
      provider: gcs               # gcs | s3; required, never guessed
      operation: object_put
      bucket: my-reports
      key: "daily/{{ workload.day }}.json"
      content:
        status: ok
        day: "{{ workload.day }}"
      auth: my_gcp_credential     # omit to use ambient credentials
```

Validate and run locally:

```sh
noetl dsl validate playbook.yaml --runtime local --strict
noetl run playbook.yaml -r local
```

## Operations and fields

There are no aliases for operation names or operation-specific fields (beyond the documented `timeout_seconds`/`timeout` and `auth:` credential spellings below). Unknown keys, keys that belong to
the other provider, and non-blank keys that do not apply to the chosen operation fail
validation and runtime execution.

| `operation` | Required | Optional |
|---|---|---|
| `bucket_create` | `bucket` | `project` (gcs), `location`, `exist_ok` (`false`) |
| `bucket_list` | — | `project` (gcs), `prefix`, `max_results`, `page_token` |
| `bucket_delete` | `bucket` | `missing_ok` (`false`) |
| `object_put` | `bucket`, `key`, one of `content` or `file_path` | `content_format`, `content_type`, `metadata`, `max_inline_bytes` |
| `object_get` | `bucket`, `key` | `file_path`, `content_format`, `max_inline_bytes`, `include_metadata` (`false`), `missing_ok` (`false`) |
| `object_list` | `bucket` | `prefix`, `delimiter`, `max_results`, `page_token` |
| `object_head` | `bucket`, `key` | — |
| `object_delete` | `bucket`, `key` | `missing_ok` (`true`; `false` is gcs only) |

Common fields accepted by every operation:

| Field | Applies to | Notes |
|---|---|---|
| `provider` | all (required) | `gcs` or `s3`. Using a provider whose Cargo feature was not compiled in fails with a configuration error naming the missing feature. |
| `endpoint` | all | Server root URL (without `/storage/v1` for GCS). |
| `auth` | all | Alias string, `{credential: <alias>}`, literal/templated mapping, or `{mode: none}`. |
| `anonymous` | all | Boolean (`false` default). Setting both `anonymous: true` and `auth` is an error. |
| `timeout_seconds` / `timeout` | all | Integer `1` to `86400` (default `300`). Setting both to different values is an error. |
| `region` | `s3` | Defaults to `auth.region`, `AWS_REGION`, `AWS_DEFAULT_REGION`, then `us-east-1`. |
| `addressing` | `s3` | `auto` (default), `path`, or `virtual`. |

Additional field rules:

- **GCS `project`:** An effective project is needed for GCS `bucket_create` and
  `bucket_list`, resolved from step `project`, then `auth.project` (ignored when
  `STORAGE_EMULATOR_HOST` supplies the endpoint, i.e. no step `endpoint` is set), then `GOOGLE_CLOUD_PROJECT`, then
  `GCLOUD_PROJECT`. With `STORAGE_EMULATOR_HOST` or a plain `http://` endpoint, it
  defaults to `test-project`.
- **Single-pass verbatim rendering:** The CLI renders each field once before calling
  the tool. Text stays text: `key`, `prefix`, and `delimiter` are not coerced, so
  values such as `"007"` or `"true"` are sent as written, and `content` keeps
  trailing newlines intact. A value that is one lone `{{ expression }}` preserves its
  structured type (useful for `content` or `auth`).
- **Bucket names:** 3 to 222 characters of `[a-z0-9._-]`, starting and ending with a
  lowercase letter or digit, and containing no `..`.
- **Keys:** At most 1024 bytes; cannot contain CR, LF, NUL, or path segments `.` or
  `..`.
- **`location`:** At most 64 characters of `[A-Za-z0-9-]`.
- **`metadata`:** Names are lower-cased, at most 128 characters, and restricted to
  `[a-z0-9_-]`; values must be printable ASCII without leading, trailing, or repeated
  spaces.
- **`missing_ok` on `object_delete`:** Defaults to `true`. Setting `missing_ok: false`
  on `provider: s3` is an error because S3 does not report whether the key existed.

## Payloads

### Inline `content`

| `content_format` | `object_put` accepts | Default `content_type` |
|---|---|---|
| `auto` (default) | string as UTF-8 text; non-string (except `null`) as JSON | `text/plain; charset=utf-8` or `application/json` |
| `text` | string | `text/plain; charset=utf-8` |
| `json` | any value, including `null`, JSON-encoded | `application/json` |
| `base64` | base64 string, decoded before upload | `application/octet-stream` |

`content: null` is an error unless `content_format: json` is set (which writes JSON
`null`).

On inline `object_get`, the result includes `content` and `content_format`. With
`content_format: auto`, JSON content types decode to JSON values, valid UTF-8 returns
as text, and non-UTF-8 bytes return as `base64`. Inline uploads and downloads are
capped by `max_inline_bytes` (default **10 MiB**, ceiling **100 MiB**).

Objects stored with `Content-Encoding: gzip` are returned as stored:
`content_encoding` is `"gzip"` and inline `auto` output is `base64` (explicit `text`
or `json` fails; use `base64` or `file_path`).

### Streaming `file_path`

Use `file_path` (instead of `content`) to stream large or binary objects:

- **Incompatible options:** Combining `file_path` with any `content_format` other than
  `auto`, or with `max_inline_bytes`, is a configuration error.
- **Relative paths:** `file_path` and `auth.service_account_file` resolve relative to
  the playbook directory.
- **Upload (`object_put`):** Reads a regular file (may be empty). If the file size
  changes during upload, the step fails and nothing is stored. Default `content_type`
  is inferred from the file extension (`.json`, `.csv`, `.txt`, `.html`, `.xml`,
  `.parquet`, `.gz`, `.zip`, `.pdf`, `.png`, `.jpg`/`.jpeg`, else
  `application/octet-stream`).
- **Download (`object_get`):** Streams to a temporary file beside the destination
  (creating parent directories) and renames atomically when complete. A failed download
  leaves any existing file untouched. On Unix, new files are created with mode `0600`.

## Authentication and templated per-tenant `auth:`

| `auth` form | Meaning |
|---|---|
| `my_alias` or `{credential: my_alias}` | Credential alias resolved from the local credential store first (`noetl credential set <alias>` or `NOETL_CREDENTIAL_<ALIAS>`), then root `keychain:`. Stored values are JSON objects for S3 (`access_key_id`, `secret_access_key`, optional `session_token`) and JSON objects, service-account JSON, or plain bearer tokens for GCS. |
| Mapping (table below) | Literal or templated credential values; never looked up as an alias. |
| `{mode: none}` or `anonymous: true` | Unauthenticated request. |
| Omitted | Ambient credentials (GCS ADC, or S3 `AWS_*` environment variables). |

Auth mapping modes (`mode` or `type`; may be omitted when the fields make the mode
unambiguous):

| `mode` | Provider | Fields / source |
|---|---|---|
| `none` | `gcs`, `s3` | No credential fields (unauthenticated). |
| `bearer` | `gcs` | `token` (or `access_token`) |
| `service_account` | `gcs` | `service_account_json` or `service_account_file` |
| `gcp_adc` | `gcs` | No credential fields; uses Application Default Credentials. |
| `static` | `s3` | `access_key_id`, `secret_access_key`, optional `session_token` (each also accepts an `aws_` prefix; supplying both spellings of one field is an error) |
| `env` | `s3` | No credential fields; reads `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and optional `AWS_SESSION_TOKEN` from the process environment. |

An `auth` mapping may also carry `endpoint`, `region`, and `project`.

Security and fail-closed rules:

- A bare string is always an alias; pass a literal token as `auth: {token: "..."}`.
- A **blank or null** `auth`, or an alias that fails to resolve, is an error — it
  never silently falls back to ambient credentials.
- **Ambient credentials:** When `auth` is omitted, GCS ADC is sent only to
  `*.googleapis.com`; an explicit `auth: {mode: gcp_adc}` is also sent to a custom
  `https://` endpoint. S3 ambient
  auth reads `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and optional
  `AWS_SESSION_TOKEN` only — AWS profiles, SSO, web identity, and EC2/ECS/EKS
  instance or task roles are not supported.
- A service-account key's `token_uri` must point to a Google host.

### Per-tenant templated `auth:` (`keychain_refs`)

Because local-only tool steps (`provider`, `auth`, `sink`, `object_store`) are
represented by placeholders in the core playbook model, `noetl/cli` `v9.28.0` scans
their YAML templates into a `keychain_refs` side table before execution. That lets
you interpolate root `keychain:` entries directly into per-tenant `auth:` mappings
(in both single tools and tool lists):

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: tenant_report
keychain:
  - name: tenant_a
    credential: tenant_a_s3
  - name: tenant_b
    credential: tenant_b_s3
workflow:
  - step: start
    tool:
      kind: object_store
      provider: s3
      endpoint: https://minio.example.com
      region: us-east-1
      operation: object_put
      bucket: tenant-a-reports
      key: "daily/report.json"
      content:
        tenant: a
      auth:
        access_key_id: "{{ keychain.tenant_a.access_key_id }}"
        secret_access_key: "{{ keychain.tenant_a.secret_access_key }}"
```

The side-table scanner follows MiniJinja syntax: `{% raw %}` blocks, comments, string
literals, and literal keys of tool/`auth`/`content` mappings are skipped (while nested
keys inside rendered pipeline `input`/`set` values are scanned). Dot-form aliases stop
at `-` (subtraction); for a hyphenated alias use bracket syntax such as
`{{ keychain['my-alias'].field }}`. Secret Manager values are all registered with the
CLI output scrubber; values from the local credential store are registered by its
policy (secret keys and DSN passwords, not hosts or usernames).

## Endpoints and local emulators

The first source set wins; every result reports which one was used in
`endpoint_source`:

| Precedence | `gcs` | `s3` | `endpoint_source` |
|---|---|---|---|
| 1 | step `endpoint` | step `endpoint` | `step` |
| 2 | `STORAGE_EMULATOR_HOST` | `endpoint` in `auth` | `emulator_env` (gcs) / `credential` (s3) |
| 3 | `endpoint` in `auth` | `AWS_ENDPOINT_URL_S3`, then `AWS_ENDPOINT_URL` | `credential` (gcs) / `aws_env` (s3) |
| 4 | `https://storage.googleapis.com` | `https://s3.<region>.amazonaws.com` | `default` |

Provider endpoint rules:

- **GCS + `STORAGE_EMULATOR_HOST`:** GCS-only, when `STORAGE_EMULATOR_HOST` supplies
  the endpoint (no step `endpoint` is set). Requests are always anonymous; `auth`
  is shape-checked and the tool skips its own credential alias lookup, so a playbook
  using alias or literal `auth` can run against an emulator with no local secret.
  (Templated `{{ keychain.* }}` references are still resolved by the runner before the
  step runs and fail if missing.)
- **GCS plain HTTP vs HTTPS:** An explicit `http://` endpoint with no `auth` is
  anonymous; pairing explicit credentials with plain `http://` fails closed (tokens
  are never sent over plaintext). A custom `https://` endpoint requires explicit
  `auth`. Endpoints must be the server root without `/storage/v1`.
- **S3 endpoints, addressing, and HTTP:** Plain `http://` is allowed with credentials
  for local S3-compatible servers (MinIO, RustFS), because SigV4 does not send the
  secret key on the wire (prefer `https://` when using a `session_token`, which is
  sent as a header). `AWS_IGNORE_CONFIGURED_ENDPOINT_URLS=true` suppresses both
  `AWS_ENDPOINT_URL_S3` and `AWS_ENDPOINT_URL`. Default AWS endpoints use
  `.amazonaws.com.cn` for `cn-*` regions, and `region: auto` requires an explicit
  `endpoint`. `addressing: auto` uses virtual-hosted style on the default AWS endpoint
  when the bucket is a single DNS label, and path-style everywhere else.
- **Redirects and proxies:** HTTP redirects are never followed. Standard proxy
  environment variables apply, so set `NO_PROXY=127.0.0.1,localhost` when talking to a
  local emulator behind `HTTP_PROXY`.

### Running against local emulators

```sh
# GCS emulator (fake-gcs-server defaults to self-signed HTTPS, so pass -scheme http)
docker run --rm -d -p 127.0.0.1:4443:4443 fsouza/fake-gcs-server \
  -scheme http -public-host 127.0.0.1:4443
STORAGE_EMULATOR_HOST=127.0.0.1:4443 noetl run playbook.yaml -r local

# S3-compatible emulator (MinIO, bound to loopback with explicit dev credentials)
docker run --rm -d -p 127.0.0.1:9000:9000 \
  -e MINIO_ROOT_USER=local-dev \
  -e MINIO_ROOT_PASSWORD=local-dev-secret \
  cgr.dev/chainguard/minio server /data
# Set endpoint: http://127.0.0.1:9000 and static auth using the MinIO user/password above
```

## Results

Every successful result includes `provider`, `operation`, `status_code`, `auth_mode`
(`anonymous`, `bearer`, `service_account`, `gcp_adc`, `static`, or `env`), and
`endpoint_source`, plus `bucket`, `key`, and `uri` where applicable.

| `operation` | Additional result fields |
|---|---|
| `bucket_create` | `created`, `location`, `project` (gcs) |
| `bucket_list` | `buckets` (`name`, `location`, `created_at`), `count`, `truncated`, `next_page_token` |
| `bucket_delete` | `deleted` |
| `object_put` | `size`, `etag`, `content_type`, `generation` (gcs), `version_id` (s3), `file_path` |
| `object_get` | `exists`, `size`, `etag`, `content_type`, `content_encoding`, `last_modified`, `metadata`, `generation`, `version_id`, plus `content` and `content_format` or `file_path` |
| `object_head` | same metadata fields as `object_get`, without payload |
| `object_list` | `objects` (`key`, `size`, `etag`, `last_modified`, `content_type`), `prefixes`, `prefix`, `delimiter`, `count`, `truncated`, `next_page_token` |
| `object_delete` | `deleted`, `existed` (`null` when the provider does not report it, as on S3) |

Result nuances:

- **Pagination:** `bucket_list` and `object_list` return one page of at most
  `max_results` (`1`–`1000`, default `1000`). Pass `next_page_token` back as
  `page_token` for the next page.
- **`include_metadata: true`:** On `object_get`, `metadata` is populated only when
  `include_metadata: true`. On GCS this issues a metadata request first and then
  fetches that exact `generation` (failing if no usable generation is present).
- **`missing_ok` and 404s:** On S3, `missing_ok` requires a 404 XML error body with
  code `NoSuchKey` (`object_get`) or `NoSuchBucket` (`bucket_delete`); other 404s
  error. On GCS, any 404 counts as missing.
- **`object_head` on missing objects:** Succeeds with `exists: false`. On S3 HEAD
  404s (which have no body), MinIO's `x-minio-error-code` header distinguishes
  `NoSuchKey` from `NoSuchBucket`; non-XML gateway error pages fail; otherwise AWS
  and RustFS report `exists: false` (use `object_list` to distinguish a missing
  bucket).
- **`exist_ok`:** Accepts only a bucket the caller already has access to.

## Failures, retries, and bundles

An HTTP failure returns an error result with `status_code` and
`error: {code, category}`. Raw server error bodies are not copied into errors so
signed S3 headers cannot leak.

Retries happen **only** when the tool has a `retry:` mapping (for example
`retry: {max_retries: 2}`); without `retry:`, the tool runs once. When `retry:` is
configured:

| Situation | Behavior |
|---|---|
| Invalid config, unreadable local file, payload over `max_inline_bytes` | Configuration error; not retried |
| Connection failed or timed out before connecting (DNS, TCP, proxy, TLS) | Retryable (including creates, puts, and deletes) |
| Read lost connection, or writing a started download failed | Retryable |
| Read got 5xx or 3xx/4xx, or mutation got 3xx/4xx other than `408` | Error result; retried when `retry:` is set and status is in `retry_on_status` (default `429`, `502`, `503`, `504`) |
| Create, put, or delete with lost response, `408`, `5xx`, timeout after connecting, or a `2xx` with an unreadable body | **Ambiguous side effect — never retried automatically** |

Each mutation (`bucket_create`, `bucket_delete`, `object_put`, `object_delete`) opens
its own connection so the tool knows whether bytes may have been sent; reads share
pooled connections. After an ambiguous mutation error, check state with `object_head`
or `bucket_list` before repeating the write.

### Compiled bundles (`noetl compile`)

- `noetl compile` records the exact storage host from `plan()` when literal fields
  determine it: `storage.googleapis.com` for GCS, the S3 host (including the bucket
  prefix `<bucket>.s3.<region>.amazonaws.com` under virtual-hosted addressing, or
  `s3.<region>.amazonaws.com` for path-style, with `.amazonaws.com.cn` for `cn-*`
  regions), or a literal `endpoint` host. It never
  records `*`. If a required field is templated (or S3 lacks both `endpoint` and
  `region`), `noetl compile` warns and records no host.
- At runtime, bundle capability checks cover the actual effective host (including
  `STORAGE_EMULATOR_HOST`, `AWS_ENDPOINT_URL*`, or credential `endpoint`). `noetl run`
  defaults to `warn` (prints a warning and continues), while `serve` and `subscribe`
  default to `enforce` (refuses an undeclared host unless `--allow-host` permits it).
- Under `enforce`, `file_path` and `auth.service_account_file` must stay inside the
  playbook's data directory (for a bundle, the directory containing the `.noetl` file)
  after resolving symlinks.

## Limits

- **Single HTTP request only:** No S3 multipart upload and no GCS resumable upload
  (S3 single-PUT maximum is **5 GiB**; GCS uploads use `multipart/related` to carry
  metadata and content in one request).
- **No advanced storage operations:** No presigned URLs, server-side copy, object
  versioning management, ACLs, or lifecycle rules.
- **S3 credential sources:** Static keys, session tokens, and `AWS_*` environment
  variables only (no AWS profiles, SSO, web identity, or instance/task roles).
- **Production status:** Verified against in-process mocks and pinned local emulator
  images (`fake-gcs-server` 1.56.1, `storage-testbench` v0.67.0, MinIO, and RustFS
  1.1.0). Real GCS and AWS S3 are not claimed as production-supported yet until
  owner-approved runs against the live services are recorded.

## See also

- [Tools overview](/docs/reference/tools/) (including [Local-only kinds](/docs/reference/tools/#local-only-kinds))
- [GCS tool (retired on server)](/docs/reference/tools/gcs)
- [NATS tool](/docs/reference/tools/nats)
- [Local CLI execution](/docs/cli/local_execution)
- [Auth and keychain reference](/docs/reference/auth_and_keychain_reference)
