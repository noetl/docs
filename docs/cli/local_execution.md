---
sidebar_position: 2
title: Local Playbook Execution
description: Run NoETL playbooks locally without distributed execution
---

# Local Playbook Execution

## Overview

The `noetl run` command with local runtime executes NoETL playbooks directly using the Rust interpreter, without requiring a running server, worker, or database. This provides a lightweight way to use playbooks for automation tasks similar to taskfiles or Makefiles.

:::note[Checked against cli v6.4.5]
The local runtime reads playbooks in its own dialect, which differs from the server's
(`case:` and `vars:` work here but not on the server; `set:`, `loop:` and tool lists work
on the server but not here). See [Local and Server Dialects](/docs/cli/local_vs_server_dialect).
:::

## Runtime Selection

Local execution is one of two runtime modes available:

| Runtime | Description | Requirements |
|---------|-------------|--------------|
| **local** | Rust interpreter, no server | Just the `noetl` binary |
| **distributed** | Server-worker architecture | PostgreSQL, NoETL server/worker |

### Selecting Local Runtime

```bash
# Explicit local runtime flag
noetl run automation/deploy.yaml -r local

# Set context default to local
noetl context set-runtime local
noetl run automation/deploy.yaml  # Uses local

# No flag and no context runtime: falls through to the default, local
noetl run ./playbook.yaml
```

### Runtime Resolution Priority

1. `--runtime` / `-r` flag (explicit: `local` or `distributed`)
2. Context configuration (`noetl context set-runtime`), if that context pins one
3. Default: `local`

## Key Features

- **Standalone Execution**: No server/worker infrastructure needed
- **Auto-Discovery**: Finds `noetl.yaml` or `main.yaml` in the current directory (deprecated `run-legacy` only)
- **Target-Based**: Run specific workflow steps like taskfile targets
- **Tool Support**: Dispatches through the same `noetl-tools` registry as the distributed worker
- **Variable Templating**: `{{ … }}` token substitution with a few filters (not full Jinja2; see [Template Rendering](#template-rendering))
- **Result Capture**: Store and pass results between steps
- **Executor Validation**: Validates playbook requirements against local runtime capabilities

## Playbook Executor Section

Playbooks can declare their execution requirements using the `executor` section:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: my_automation
  path: automation/my-task

# Executor section (recommended for automation playbooks)
executor:
  profile: local           # Preferred runtime: local or distributed
  version: noetl-runtime/1 # Runtime version compatibility
  requires:                # Optional: required tools/features
    tools:
      - shell
      - http
    features:
      - jinja2

workflow:
  - step: start
    tool:
      kind: shell
      cmds:
        - echo "Hello World"
```

**Executor Fields**:
- `profile`: Preferred execution profile (`local` or `distributed`)
- `version`: Runtime version string for compatibility checking
- `requires.tools`: Capability tokens validated against the local runtime's
  declared set: `shell`, `http`, `duckdb`, `rhai`, `playbook`, `auth`, `sink`, `agent`
- `requires.features`: Validated against `case_v1`, `case_v2` (Rhai conditions),
  `loop_v1`, `vars_v1`, `jinja2`

Declaring anything outside those sets is a hard error, not a warning — the run
aborts with `requires tool '<x>' which is not supported by local runtime`.

When executing with local runtime, the CLI validates that all required tools and features are available.

## Auto-Discovery (deprecated `run-legacy` only)

:::caution
`noetl run` requires an explicit reference. Auto-discovery lives only on the
hidden, deprecated `noetl run-legacy` command; the bare invocations below fail
on `run` with a missing-argument error.
:::

`noetl run-legacy` searches the current directory with the following priority:

1. **`./noetl.yaml`** (priority)
2. **`./main.yaml`** (fallback)

This enables simplified workflow automation similar to taskfiles:

```bash
# Auto-discover playbook and run from 'start' step
noetl run-legacy

# Auto-discover playbook and run specific target
noetl run-legacy bootstrap
noetl run-legacy deploy
noetl run-legacy test

# Auto-discover with variables
noetl run-legacy bootstrap --set env=production --verbose
```

### File Resolution Algorithm

The CLI uses a **File-First Strategy** to resolve playbook paths:

1. **Explicit Path Check**: If argument contains `/` or `\` → treat as file path
2. **Extension Check**: If argument ends with `.yaml` or `.yml` → treat as file path
3. **File Existence Check**: Try to find file (as-is, with `.yaml`, with `.yml`)
4. **Auto-Discovery**: If no file found, search for `./noetl.yaml` → `./main.yaml`
5. **Target Handling**: Remaining arguments treated as target step name

**Examples**:

```bash
# Explicit file path (contains /)
noetl run automation/deploy.yaml -t production

# Explicit file by extension
noetl run deploy.yaml -t production

# File exists check (tries deploy, deploy.yaml, deploy.yml)
noetl run deploy -t production

# Auto-discover → treat first arg as target
noetl run bootstrap        # Uses ./noetl.yaml or ./main.yaml, target "bootstrap"

# Auto-discover → default to 'start'
noetl run                  # Uses ./noetl.yaml or ./main.yaml, starts at "start" step
```

## Basic Usage

```bash
# Auto-discover and run specific target
noetl run bootstrap

# Explicit playbook with target
noetl run automation/playbook.yaml -t deploy

# Auto-discover with variables
noetl run bootstrap --set env=production --set version=v2.5

# Explicit file with JSON payload
noetl run automation/playbook.yaml --payload '{"env":"production","version":"v2.5"}'

# Combine auto-discovery with payload and overrides
noetl run deploy \
  --payload '{"target":"staging","registry":"gcr.io"}' \
  --set target=production

# Verbose output with auto-discovery
noetl run bootstrap --verbose
```

## Supported Tool Types

The local runtime supports the following tool kinds (cli v6.4.5):

| Tool Kind | Description | Use Case |
|-----------|-------------|----------|
| `shell` | Execute shell commands | Build scripts, file operations |
| `http` | Make HTTP requests | API calls, webhooks |
| `playbook` | Call sub-playbooks, optionally returning the child's result | Workflow composition |
| `rhai` | Embedded scripting | Complex logic, polling loops |
| `duckdb` | DuckDB queries | Local analytics |
| `auth` | Credential and token steps | Authenticating later steps |
| `sink` | Write a step's result to a sink | Persisting output |
| `provider` | Cloud provider operations (plan and apply), using the same tool as the worker | Infrastructure as Playbook |
| `agent` | A Claude tool-use loop whose tools are playbooks | AI agent steps |
| `mcp` | Call a tool on an MCP server (a `mcp/<path>` catalog server needs an endpoint env var locally) | MCP integrations |
| `noop` | Does nothing, deliberately | Placeholders, routing |

Any other kind makes the whole playbook fail at load. See
[Unsupported Tool Handling](#limitations).

The 9.x releases expanded local support with `postgres` (v9.3.0), `subscription`
(v9.15.0; Pub/Sub `publish` and `extend` in v9.21.0; see the
[Subscription tool](/docs/reference/tools/subscription)), `wasm` (v9.21.0; see
[Local `kind: wasm`](/docs/cli/wasm)), `python` (v9.25.0), single-tool `workbook`,
tool lists, `keychain:`, and from cli v9.28.0 the local-CLI-only `kind: object_store`
tool for GCS and S3-compatible stores (see the
[Object Store tool](/docs/reference/tools/object_store)).

### Shell Commands

Execute operating system commands:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: shell_example

executor:
  profile: local
  version: noetl-runtime/1
  
workflow:
  - step: start
    next:
      - step: build
  
  - step: build
    desc: "Build Podman image"
    tool:
      kind: shell
      cmds:
        - "podman build -t myapp:latest ."
        - "podman push myapp:latest"
    next:
      - step: end
  
  - step: end
```

**cmds Format**:
- **String**: Single command or multiline script
- **Array**: Multiple commands executed sequentially

**Example with multiline string**:
```yaml
tool:
  kind: shell
  cmds: |
    echo "Starting build..."
    podman build -t app:latest .
    echo "Build complete"
```

### HTTP Requests

Make REST API calls with automatic GCP authentication support:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: http_example

executor:
  profile: local
  version: noetl-runtime/1

workload:
  api_base: "https://api.example.com"
  api_token: "secret-token"

workflow:
  - step: start
    next:
      - step: fetch_data
  
  - step: fetch_data
    desc: "Fetch user data"
    tool:
      kind: http
      method: GET
      url: "{{ workload.api_base }}/users/1"
      headers:
        Authorization: "Bearer {{ workload.api_token }}"
        Content-Type: "application/json"
      params:
        include: "profile,settings"
    vars:
      user_data: "{{ fetch_data.result }}"
    next:
      - step: process_data
  
  - step: process_data
    desc: "Process fetched data"
    tool:
      kind: shell
      cmds:
        - "echo '{{ vars.user_data }}' | jq '.name'"
    next:
      - step: end
  
  - step: end
```

**HTTP Tool Fields**:
- `method`: GET, POST, PUT, DELETE, PATCH (default: GET)
- `url`: Target URL (supports templating)
- `headers`: Optional request headers (map)
- `params`: Optional query parameters (map)
- `body`: Optional request body (string)

**Response Handling**:
- HTTP responses are captured as strings
- Use `vars:` to extract results for later steps
- Reference via `{{ step_name.result }}`

### Playbook Composition

Call other playbooks as sub-workflows:

**Parent Playbook** (`parent.yaml`):
```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: parent_playbook

workload:
  environment: "production"
  version: "v2.5.5"

workflow:
  - step: start
    next:
      - step: call_build
  
  - step: call_build
    desc: "Build application"
    tool:
      kind: playbook
      path: ./build.yaml
      args:
        image_tag: "{{ workload.version }}"
        build_env: "{{ workload.environment }}"
    next:
      - step: call_deploy
  
  - step: call_deploy
    desc: "Deploy application"
    tool:
      kind: playbook
      path: ./deploy.yaml
      args:
        image_tag: "{{ workload.version }}"
        target_env: "{{ workload.environment }}"
    next:
      - step: end
  
  - step: end
```

**Child Playbook** (`build.yaml`):
```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: build_child

workflow:
  - step: start
    next:
      - step: build_image
  
  - step: build_image
    desc: "Build Podman image"
    tool:
      kind: shell
      cmds:
        - "echo 'Building image: {{ workload.image_tag }}'"
        - "echo 'Environment: {{ workload.build_env }}'"
        - "podman build -t app:{{ workload.image_tag }} ."
    next:
      - step: end
  
  - step: end
```

**Argument Passing**:
- Parent passes `args` map to child playbook
- Child receives args as `workload.*` variables
- Example: `args: {image_tag: "v2.5"}` → `{{ workload.image_tag }}`

**Returning the child's result** (CLI 5.6.0 and later): by default a
`kind: playbook` step has no result. To use what the child produced, set
`return_result: true`:

```yaml
  - step: lookup
    tool:
      kind: playbook
      path: ./lookup.yaml
      args: { id: "{{ workload.id }}" }
      return_result: true     # the step's result is the child's result
      result_step: fetch      # optional: a specific child step
    next:
      - step: use_it

  - step: use_it
    tool:
      kind: shell
      cmds:
        - echo "{{ lookup.result }}"
```

- Without `result_step`, the result is the child's final result: that of the
  last child step that produced one.
- If `result_step` names a step the child never ran, the step fails with an
  error that lists the child steps that did produce results.
- The field names and the default are the same as on the distributed runtime.

### Rhai Embedded Scripting

Execute complex logic with Rhai scripting language. Rhai provides a safe, sandboxed scripting environment with built-in HTTP and authentication support:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: rhai_example

executor:
  profile: local
  version: noetl-runtime/1

workload:
  project_id: my-gcp-project
  cluster_name: my-cluster
  region: us-central1

workflow:
  - step: start
    next:
      - step: poll_cluster_status

  - step: poll_cluster_status
    desc: "Poll GKE cluster status until running"
    tool:
      kind: rhai
      code: |
        // Get GCP authentication token
        let token = get_gcp_token();
        
        // Build API URL
        let url = "https://container.googleapis.com/v1/projects/" 
          + project_id + "/locations/" + region + "/clusters/" + cluster_name;
        
        // Poll until cluster is running
        let max_attempts = 60;
        let attempt = 0;
        let status = "";
        
        while attempt < max_attempts {
          attempt += 1;
          log("Poll attempt " + attempt + "/" + max_attempts);
          
          // Make authenticated HTTP request
          let response = http_get_auth(url, token);
          let data = parse_json(response);
          
          status = data["status"];
          log("Cluster status: " + status);
          
          if status == "RUNNING" {
            break;
          }
          
          // Wait 10 seconds before next poll
          sleep(10000);
        }
        
        // Return result
        #{
          "status": status,
          "attempts": attempt,
          "endpoint": if status == "RUNNING" { data["endpoint"] } else { "" }
        }
    vars:
      cluster_status: "{{ poll_cluster_status.status }}"
      cluster_endpoint: "{{ poll_cluster_status.endpoint }}"
    next:
      - step: end

  - step: end
```

**Rhai Built-in Functions**:
- `http_get(url)`: Make unauthenticated GET request
- `http_get_auth(url, token)`: Make authenticated GET request with Bearer token
- `http_post(url, body)`: Make POST request
- `http_post_auth(url, body, token)`: Make authenticated POST request
- `http_delete_auth(url, token)`: Make authenticated DELETE request
- `get_gcp_token()`: Get GCP Application Default Credentials token
- `parse_json(string)`: Parse JSON string to object
- `to_json(object)`: Convert object to JSON string
- `sleep(ms)`: Sleep for milliseconds
- `log(message)`: Print log message
- `env(name)`: Get environment variable

**Use Cases**:
- Polling loops (wait for resource status)
- Complex conditional logic
- API orchestration with authentication
- Infrastructure automation (GCP, AWS, etc.)

## Variable System

### Workload Variables

Global variables defined in playbook:

```yaml
workload:
  api_url: "https://api.example.com"
  timeout: 30
  retries: 3

workflow:
  - step: api_call
    tool:
      kind: http
      url: "{{ workload.api_url }}/endpoint"
```

### Command-Line Variables

Override or add variables at runtime using `--set`:

```bash
noetl run playbook.yaml --set api_url=https://staging.api.com --set timeout=60
```

**Variable Format**:
- Key-value pairs: `--set key=value`
- Multiple variables: `--set var1=value1 --set var2=value2`
- Values become available as both `{{ key }}` and `{{ workload.key }}`

### JSON Payload/Workload

Pass multiple variables as JSON object (matches server API behavior):

```bash
# Using --payload parameter
noetl run playbook.yaml --payload '{"target":"production","version":"v2.5.5"}'

# Using --workload alias (same behavior)
noetl run playbook.yaml --workload '{"env":"staging","debug":true}'

# Combine with --set (--set values override payload)
noetl run playbook.yaml \
  --payload '{"target":"production","registry":"gcr.io"}' \
  --set target=staging
```

**Payload Features**:
- **JSON Object**: Must be valid JSON object (not array or primitive)
- **Multiple Variables**: Pass many variables in one parameter
- **Override Precedence**: `--set` values override `--payload` values
- **Variable Accessibility**: Payload variables accessible as `{{ key }}` and `{{ workload.key }}`
- **Alias Support**: `--payload` and `--workload` are interchangeable

**Merge Behavior**:

By default, payload does shallow merge (override) with playbook workload:

```bash
# Shallow merge (default) - payload overrides playbook values
noetl run playbook.yaml --payload '{"target":"staging"}'

```

There is no deep merge: `noetl run` has no `--merge` flag (only the hidden, deprecated
`run-legacy` accepts one).

**Example Playbook**:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: deployment_automation

workload:
  target: "development"  # Default value
  registry: "docker.io"
  version: "latest"

workflow:
  - step: start
    tool:
      kind: shell
      cmds:
        - 'echo "Deploying to {{ workload.target }}"'
        - 'echo "Registry: {{ workload.registry }}"'
        - 'echo "Version: {{ workload.version }}"'
```

Use `{{ workload.<key> }}` here. A plain `{{ target }}` resolves only for keys passed with
`--set` or `--payload`; a default that comes only from the playbook's `workload:` stays as
the literal text `{{ target }}`. Quote a command that contains `: `, or YAML reads it as a
mapping.

**Usage Examples**:

```bash
# Use defaults from playbook
noetl run deploy.yaml
# Output: target=development, registry=docker.io, version=latest

# Override with payload
noetl run deploy.yaml --payload '{"target":"production","version":"v2.5.5"}'
# Output: target=production, registry=docker.io, version=v2.5.5

# Override with --set (takes precedence over payload)
noetl run deploy.yaml \
  --payload '{"target":"staging","version":"v2.0"}' \
  --set target=production
# Output: target=production, registry=docker.io, version=v2.0

# Mix payload and individual variables
noetl run deploy.yaml \
  --payload '{"version":"v2.5.5","debug":true}' \
  --set target=production \
  --set registry=gcr.io
# Output: target=production, registry=gcr.io, version=v2.5.5, debug=true
```

**API Compatibility**:

The `--payload` parameter matches the server API's execution request format:

```python
# Server API request
POST /api/run
{
  "playbook": "automation/deploy",
  "args": {"target": "production", "version": "v2.5.5"},
  "merge": false
}

# Equivalent CLI command
noetl run automation/deploy.yaml --payload '{"target":"production","version":"v2.5.5"}'
```

### Vars Extraction

Extract values from step results:

```yaml
- step: fetch_user
  tool:
    kind: http
    url: "{{ workload.api_base }}/users/1"
  vars:
    user_id: "{{ fetch_user.result }}"  # Extract from result
    user_name: "{{ fetch_user.result }}"
  next:
    - step: use_data

- step: use_data
  tool:
    kind: shell
    cmds:
      - "echo 'User: {{ vars.user_id }}'"
```

### Template Rendering

The local runtime substitutes tokens; it does not run a Jinja2 engine
(`noetl-executor/src/template.rs`). Supported tokens:
- `{{ workload.variable }}` - Workload variables
- `{{ variable }}` - Keys passed with `--set` or `--payload`
- `{{ vars.variable }}` - Extracted variables from vars blocks
- `{{ input.key }}`, `{{ args.key }}` - A step's `input:` and an arc's `args:`
- `{{ step_name.result }}` - Step execution results, as one string
- One filter per token: `lower`, `upper`, `trim` or `default`

Expressions such as `{{ 1 + 1 }}` or `{{ x.items | length }}` are not evaluated, and a
token whose name is unknown is left in the output as it is. Step `set:` is not applied
locally, so `{{ ctx.* }}` names never resolve here.

## Target Execution

Run specific workflow steps by name:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: automation_tasks

workflow:
  - step: start
    next:
      - step: test
  
  - step: build
    desc: "Build application"
    tool:
      kind: shell
      cmds:
        - "cargo build --release"
  
  - step: test
    desc: "Run tests"
    tool:
      kind: shell
      cmds:
        - "cargo test"
  
  - step: deploy
    desc: "Deploy to production"
    tool:
      kind: shell
      cmds:
        - "./scripts/deploy.sh production"
```

**Usage**:
```bash
# Run full workflow (starts from the first step)
noetl run automation_tasks.yaml

# Run only build step
noetl run automation_tasks.yaml --target build

# Run only deploy step
noetl run automation_tasks.yaml -t deploy
```

**Default Behavior**:
- If no target is given: starts from `executor.spec.entry_step` if set, otherwise from the
  **first step in the workflow list**, whatever its name
- If a target is given (`--target`/`-t`): starts from that step and follows its `next`
- A target that names no step fails with `Step '<name>' not found`

The target is a flag. `noetl run <file> <step>` fails with `unexpected argument`.

## Conditional Flow Control

Control workflow execution with `case/when/then/else` conditions:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: conditional_deployment

workload:
  environment: "production"
  deploy: "true"

workflow:
  - step: start
    desc: "Route based on environment"
    case:
      - when: "{{ workload.environment }} == production"
        then:
          next:
            - step: prod_setup
      - when: "{{ workload.environment }} == staging"
        then:
          next:
            - step: staging_setup
        else:
          - step: dev_setup
  
  - step: prod_setup
    tool:
      kind: shell
      cmds:
        - "echo 'Production setup with high availability'"
    next:
      - step: deploy
  
  - step: staging_setup
    tool:
      kind: shell
      cmds:
        - "echo 'Staging setup with standard config'"
    next:
      - step: deploy
  
  - step: dev_setup
    tool:
      kind: shell
      cmds:
        - "echo 'Development setup with debug mode'"
    next:
      - step: deploy
  
  - step: deploy
    desc: "Conditional deployment"
    case:
      - when: "{{ workload.deploy }} == true"
        then:
          next:
            - step: deploy_app
      - when: "{{ workload.deploy }} != true"
        then:
          next:
            - step: skip_deploy
  
  - step: deploy_app
    tool:
      kind: shell
      cmds:
        - "kubectl apply -f deployment.yaml"
    next:
      - step: verify_app
  
  - step: verify_app
    tool:
      kind: shell
      cmds:
        - "kubectl rollout status deployment/app"
  
  - step: skip_deploy
    tool:
      kind: shell
      cmds:
        - "echo 'Deployment skipped'"
```

**Conditional Features**:
- **when**: Condition expression (supports `==`, `!=`, `in`, `not in`, `not`, `and`, `or`,
  truthy checks), or `rhai:` with a Rhai expression
- **then**: a mapping with `next:`, a list of targets. In cli v6.4.5 the list form
  `then: [- step: x]` parses but routes nowhere, so always write `then: {next: [...]}`
- **then.next** is exclusive: only the first target whose `when` is true (or absent) runs.
  To run steps in sequence, chain them with each step's own `next`
- **else**: Optional list of targets, run when that entry's condition is false
- **Multiple cases**: First matching condition wins

:::caution[Local only]
The server refuses `case:` blocks. On the server, route with `next.arcs` and `when:`; see
[Local and Server Dialects](/docs/cli/local_vs_server_dialect).
:::

**Supported Operators**:
- `{{ var }} == value` - Equality check
- `{{ var }} != value` - Inequality check
- `{{ var }}` - Truthy check (not empty, not "false", not "0")

**Priority**: `case` conditions are evaluated before `next` steps

**Example execution**:
```bash
# Production deployment
noetl run deployment.yaml --set workload.environment=production --set workload.deploy=true --verbose

# Staging without deployment
noetl run deployment.yaml --set workload.environment=staging --set workload.deploy=false --verbose

# Development (fallback to else)
noetl run deployment.yaml --set workload.environment=development --verbose
```

## Use Cases

### 1. Build Automation

Replace Makefiles with NoETL playbooks:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: build_automation

workflow:
  - step: clean
    tool:
      kind: shell
      cmds:
        - "rm -rf target/"
        - "cargo clean"
  
  - step: build
    tool:
      kind: shell
      cmds:
        - "cargo build --release"
  
  - step: test
    tool:
      kind: shell
      cmds:
        - "cargo test --all"
```

```bash
noetl run build.yaml --target clean
noetl run build.yaml --target build
noetl run build.yaml --target test
```

### 2. CI/CD Pipelines

Orchestrate deployment steps:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: ci_pipeline

workload:
  registry: "gcr.io/myproject"
  version: "v2.5.5"

workflow:
  - step: start
    next:
      - step: build_image
  
  - step: build_image
    tool:
      kind: shell
      cmds:
        - "podman build -t {{ workload.registry }}/app:{{ workload.version }} ."
    next:
      - step: push_image
  
  - step: push_image
    tool:
      kind: shell
      cmds:
        - "podman push {{ workload.registry }}/app:{{ workload.version }}"
    next:
      - step: deploy_k8s
  
  - step: deploy_k8s
    tool:
      kind: shell
      cmds:
        - "kubectl set image deployment/app app={{ workload.registry }}/app:{{ workload.version }}"
```

### 3. API Testing

Test REST endpoints:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: api_tests

workload:
  api_base: "http://localhost:8080"

workflow:
  - step: start
    next:
      - step: health_check
  
  - step: health_check
    tool:
      kind: http
      url: "{{ workload.api_base }}/health"
    next:
      - step: test_create
  
  - step: test_create
    tool:
      kind: http
      method: POST
      url: "{{ workload.api_base }}/api/users"
      headers:
        Content-Type: "application/json"
      body: '{"name": "Test User", "email": "test@example.com"}'
    vars:
      user_id: "{{ test_create.result }}"
    next:
      - step: test_get
  
  - step: test_get
    tool:
      kind: http
      url: "{{ workload.api_base }}/api/users/{{ vars.user_id }}"
    next:
      - step: test_delete
  
  - step: test_delete
    tool:
      kind: http
      method: DELETE
      url: "{{ workload.api_base }}/api/users/{{ vars.user_id }}"
```

### 4. Multi-Service Orchestration

Coordinate multiple services:

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: service_orchestration

workflow:
  - step: start
    next:
      - step: deploy_database
  
  - step: deploy_database
    tool:
      kind: playbook
      path: ./database/deploy.yaml
      args:
        environment: "staging"
    next:
      - step: deploy_backend
  
  - step: deploy_backend
    tool:
      kind: playbook
      path: ./backend/deploy.yaml
      args:
        environment: "staging"
        db_host: "{{ vars.db_endpoint }}"
    next:
      - step: deploy_frontend
  
  - step: deploy_frontend
    tool:
      kind: playbook
      path: ./frontend/deploy.yaml
      args:
        environment: "staging"
        api_url: "{{ vars.backend_url }}"
```

## Comparison with Distributed Execution

| Feature | Local (`noetl run`) | Distributed (Server/Worker) |
|---------|---------------------|---------------------------|
| Infrastructure | None required | Server + Worker + Database + NATS |
| Use Case | Automation scripts | Production workflows |
| Scalability | Single machine | Distributed execution |
| Event Log | No persistence | Full event tracking |
| Observability | Stdout only | ClickHouse, metrics, traces |
| Authentication | Local credential store (`NOETL_CREDENTIAL_<ALIAS>` or `noetl credential set`) and root `keychain:` (including `http`, `agent`, and `object_store` steps in v9.28.0) | Server credential store and keychain |
| Tool Support | shell, http, playbook, duckdb, auth, sink, rhai, provider, agent, mcp, noop, plus postgres (v9.3.0), subscription (v9.15.0; publish/extend v9.21.0), wasm (v9.21.0), python (v9.25.0), single-tool workbook, and object_store (v9.28.0) | The server's tool kinds (postgres, python, workbook, …); `provider`, `auth`, `sink`, and `object_store` are not admitted by the server |
| Resumability | No | Yes (event-driven) |

**When to use local execution**:
- Development and testing
- CI/CD automation
- Build scripts and deployment tasks
- One-off administrative tasks
- Environments without infrastructure

**When to use distributed execution**:
- Production data pipelines
- Complex multi-step workflows
- Long-running processes
- Workflows requiring database integration
- Enterprise environments with credential management

## Command Reference

### noetl run

Execute a playbook locally:

```bash
noetl run <ref> [options]
```

**Arguments**:
- `<ref>`: Path to the YAML playbook file (required). Catalog references need `-r distributed`

**Options** (cli v6.4.5, `noetl run --help`):
- `-r, --runtime <local|distributed|auto>`: where to run (default: context, else local)
- `-t, --target <step>`: start from this step (local runtime only; default: the first step)
- `--set <key>=<value>`: Set variable (repeatable)
- `--payload <json>` (alias `--workload`), `-i, --input <file>`: workload values
- `-v, --verbose`: Show detailed execution output
- `--dry-run`: validate and show the plan without executing
- `-j, --json`: print the run outcome as JSON on stdout
- `--event-buffer`: record local events for `noetl push`
- `--facts-out <file>`: append `kind: provider` ownership facts to a JSONL file

**Examples**:

```bash
# Run entire playbook
noetl run automation/tasks.yaml

# Run specific step
noetl run automation/tasks.yaml --target deploy

# Pass variables
noetl run automation/tasks.yaml --set env=prod --set version=v2.5

# Verbose output
noetl run automation/tasks.yaml --target build --verbose

# Combine options
noetl run automation/tasks.yaml --target deploy \
  --set region=us-east-1 \
  --set cluster=production \
  --verbose

# Override workload variables
noetl run automation/tasks.yaml \
  --set workload.environment=staging \
  --set workload.replicas=3 \
  --verbose
```

## Limitations

:::info[CLI version note]
Items 1–6 and 8 below reflect the CLI 6.x baseline. By `noetl/cli` `v9.28.0`, the local
runtime supports `postgres`, `python`, `loop:` (sequential; `cursor` is refused), `set:`,
single-tool `workbook`, tool lists (`spec.policy` is refused at load rather than
ignored), `keychain:`, `wasm`, `subscription`, and local-CLI-only
[`object_store`](/docs/reference/tools/object_store). Server-only kinds such as
`snowflake`, `transfer`, `container`, and `nats` remain refused at load.
:::

Current local execution (CLI 6.x baseline) does NOT support:

1. **Database Tools**: postgres, snowflake and other server-side database tools (`duckdb` is supported)
2. **Python Tool**: Execution of embedded Python code
3. **Loops**: `loop:` is parsed and ignored, so the step runs once
4. **`set:`**: parsed and ignored; use step `vars:` locally
5. **Tool lists and policies**: a `tool:` list does not parse; `spec.policy` is ignored
6. **`workbook`**: refused
7. **Event Persistence**: No event log. `--event-buffer` writes a local Arrow
   Feather buffer that `noetl push` can upload later (see
   [Deployment Modes](/docs/architecture/deployment_modes))
8. **Credential Vault**: No server keychain. `credential: <alias>` in `http` and `agent`
   steps reads `NOETL_CREDENTIAL_<ALIAS>` or a file written by `noetl credential set`
9. **NATS Integration**: No message queue coordination
10. **Observability**: No metrics/traces (only stdout)

**Unsupported Tool Handling** (CLI 6.0.0 and later): a playbook that uses any
tool kind the local runtime cannot execute is refused **at load**, before any
step runs. The example below is CLI 6.x output: by `v9.28.0` the local runtime
runs `postgres` and `python`, while kinds such as `snowflake` and `container`
are still refused.
- The run exits non-zero.
- The check covers sub-playbooks and agent tool playbooks too.
- The error names every offending step and its kind:

```
Playbook 'my_playbook' uses tool kinds the local runtime cannot run:
  step `load_rows`: kind `postgres`
  step `score`: kind `python`
Local tool kinds: shell, http, playbook, duckdb, auth, sink, rhai, provider, agent, mcp, noop.
Run it on a cluster instead: noetl run my_playbook.yaml --runtime distributed
```

Before 6.0.0 the CLI printed a warning, skipped the step and still reported
the run as successful. There is no switch to restore that behaviour. A kind
name is matched exactly, so a mis-cased kind such as `Shell` is also
refused.

For kinds the local runtime still refuses (for example `snowflake`, `transfer`,
`container`, and `nats`) and other advanced features, use the distributed runtime.

## Best Practices

### 1. Structure for Reusability

Organize playbooks by function:

```
automation/
├── build/
│   ├── rust.yaml
│   ├── docker.yaml
│   └── multiarch.yaml
├── deploy/
│   ├── staging.yaml
│   └── production.yaml
└── test/
    ├── integration.yaml
    └── e2e.yaml
```

### 2. Use Workload Variables

Define defaults, override at runtime:

```yaml
workload:
  environment: "staging"  # Default
  replicas: 3
  timeout: 300

# Override:
# noetl run deploy.yaml --set environment=production --set replicas=5
```

### 3. Composition for Complex Tasks

Break large workflows into smaller playbooks:

```yaml
# main.yaml
workflow:
  - step: build
    tool:
      kind: playbook
      path: ./build/all.yaml
  
  - step: test
    tool:
      kind: playbook
      path: ./test/all.yaml
  
  - step: deploy
    tool:
      kind: playbook
      path: ./deploy/k8s.yaml
```

### 4. Error Handling

Check exit codes in shell commands:

```yaml
- step: deploy
  tool:
    kind: shell
    cmds:
      - "kubectl apply -f deployment.yaml || exit 1"
      - "kubectl rollout status deployment/app || exit 1"
```

### 5. Idempotency

Design steps to be safely re-runnable:

```yaml
- step: create_namespace
  tool:
    kind: shell
    cmds:
      - "kubectl create namespace myapp || true"  # Ignore if exists
```

## Troubleshooting

### Step Not Found Error

```
Error: Step 'start' not found
```

**Solution**: Either add a "start" step or specify a target:
```bash
noetl run playbook.yaml --target existing_step_name
```

### Template Variable Not Replaced

```
{{ workload.api_url }} appears in output
```

**Cause**: Variable not defined in workload or command line.

**Solution**: Define variable:
```yaml
workload:
  api_url: "https://api.example.com"
```

Or pass via CLI:
```bash
noetl run playbook.yaml --set api_url=https://api.example.com
```

### HTTP Request Failed

```
Error: HTTP request failed with exit code: Some(3)
```

**Cause**: curl not installed or malformed URL.

**Solution**: 
- Install curl: `brew install curl` (Mac) or `apt install curl` (Linux)
- Check URL format in playbook

### Sub-Playbook Path Not Found

```
Error: Failed to resolve playbook path
```

**Cause**: Relative path resolution issue.

**Solution**: Use paths relative to parent playbook location:
```yaml
tool:
  kind: playbook
  path: ./child.yaml  # Relative to parent playbook directory
```

## Example Files

Complete working examples are available in the `automation/examples/` directory:

### 1. HTTP API Example

**File**: [`automation/examples/http_example.yaml`](https://github.com/noetl/noetl/blob/master/automation/examples/http_example.yaml)

Demonstrates HTTP GET requests with query parameters and result extraction:

```bash
noetl run automation/examples/http_example.yaml --verbose
```

**What it does**:
- Fetches user data from jsonplaceholder API (GET request)
- Fetches user posts with query parameters
- Extracts results using `vars:` blocks
- Displays captured data using shell commands

**Key features**:
- Template variables: `{{ workload.api_base }}`
- Result capture: `{{ fetch_user.result }}`
- Vars extraction: `{{ vars.user_data }}`
- Query parameters in HTTP requests

**Expected output**:
```
📋 Running playbook: http_example
🔹 Step: fetch_user
   🌐 HTTP GET https://jsonplaceholder.typicode.com/users/1
   📥 Response: {"id": 1, "name": "Leanne Graham", ...}
🔹 Step: fetch_posts
   🌐 HTTP GET https://jsonplaceholder.typicode.com/posts?userId=1
   📥 Response: [{"userId": 1, "id": 1, "title": "...", ...}]
✅ Playbook execution completed successfully
```

### 2. Playbook Composition Example

**Files**: 
- Parent: [`automation/examples/parent_playbook.yaml`](https://github.com/noetl/noetl/blob/master/automation/examples/parent_playbook.yaml)
- Child 1: [`automation/examples/build_child.yaml`](https://github.com/noetl/noetl/blob/master/automation/examples/build_child.yaml)
- Child 2: [`automation/examples/deploy_child.yaml`](https://github.com/noetl/noetl/blob/master/automation/examples/deploy_child.yaml)

Demonstrates calling sub-playbooks with argument passing:

```bash
noetl run automation/examples/parent_playbook.yaml --verbose
```

**What it does**:
- Parent defines workload variables (`environment`, `version`)
- Calls `build_child.yaml` with args (`image_tag`, `build_env`)
- Calls `deploy_child.yaml` with args (`image_tag`, `target_env`)
- Child playbooks receive args as `{{ workload.* }}` variables

**Key features**:
- Playbook composition with `kind: playbook`
- Argument passing via `args:` map
- Template rendering in parent: `{{ workload.version }}`
- Template rendering in child: `{{ workload.image_tag }}`

**Expected output**:
```
📋 Running playbook: playbook_composition_parent
🔹 Step: call_build
   📎 Executing sub-playbook: automation/examples/./build_child.yaml
📋 Running playbook: build_child
🔹 Step: build_image
   Building image with tag: v2.5.5
   Build environment: production
🔹 Step: call_deploy
   📎 Executing sub-playbook: automation/examples/./deploy_child.yaml
📋 Running playbook: deploy_child
🔹 Step: deploy
   Deploying image: v2.5.5
   Target environment: production
✅ Playbook execution completed successfully
```

### 3. Shell Commands Example

**Example**: `automation/examples/test_local.yaml`

Demonstrates shell command execution with both string and array formats:

```bash
# Run full workflow
noetl run automation/examples/test_local.yaml --verbose

# Run specific target
noetl run automation/examples/test_local.yaml --target list_files --verbose
```

**What it does**:
- Shows multiline string commands
- Shows array of commands
- Demonstrates target-based execution
- Lists files and shows system info

**Key features**:
- `cmds` as multiline string
- `cmds` as array of commands
- Target execution (specific step names)
- Sequential command execution

**Example commands**:
```yaml
# Multiline string format
cmds: |
  echo "Running multiple commands..."
  pwd
  date

# Array format
cmds:
  - "echo 'Command 1'"
  - "echo 'Command 2'"
  - "ls -la"
```

### 4. Build Automation Example

**File**: [`automation/test.yaml`](https://github.com/noetl/noetl/blob/master/automation/test.yaml)

Real-world example for NoETL project automation (similar to taskfile):

```bash
# Register test credentials
noetl run automation/test.yaml --target register_credentials

# Register test playbooks
noetl run automation/test.yaml --target register_playbooks

# Run specific automation task
noetl run automation/test.yaml <target_name>
```

**What it does**:
- Replaces taskfile commands with playbook targets
- Registers credentials to Kubernetes cluster
- Registers playbooks to catalog
- Provides reusable automation workflows

**Key features**:
- Multiple named steps (targets)
- Calls existing shell scripts
- Uses `kubectl` commands
- Demonstrates real-world CI/CD patterns

### 5. Conditional Flow Example

**File**: [`automation/examples/conditional_flow.yaml`](https://github.com/noetl/noetl/blob/master/automation/examples/conditional_flow.yaml)

Demonstrates conditional routing with case/when/then/else:

```bash
# Production deployment
noetl run automation/examples/conditional_flow.yaml --verbose

# Staging environment without deployment
noetl run automation/examples/conditional_flow.yaml \
  --set workload.environment=staging \
  --set workload.deploy=false \
  --verbose
```

**What it does**:
- Routes to different setup steps based on environment (production/staging/dev)
- Conditionally deploys or skips deployment based on flag
- Executes multiple steps in sequence when condition matches

**Key features**:
- `case/when/then/else` conditional routing
- Comparison operators: `==`, `!=`
- Multiple steps in `then` clause
- Else fallback for unmatched conditions

**Expected output**:
```
📋 Running playbook: conditional_flow_example
🔹 Step: start
   ✓ Condition matched: {{ workload.environment }} == production
🔹 Step: prod_setup
   Setting up PRODUCTION environment
   High availability: enabled
🔹 Step: check_deploy
   ✓ Condition matched: {{ workload.deploy }} == true
   ⚡ Executing 2 steps in sequence
🔹 Step: deploy_app
   Deploying application to production...
🔹 Step: verify_deployment
   Verifying deployment...
   Health check: OK
✅ Playbook execution completed successfully
```

### 6. Unsupported Tools

A playbook that mixes a local kind (`shell`) with kinds the local runtime cannot
run (in CLI 6.x, `postgres` and `python`; by `v9.28.0`, for example `snowflake`
and `container`) no longer runs part-way. With CLI 6.0.0 and later,
`noetl run -r local` refuses it before the first step and lists every
offending step. See [Unsupported Tool Handling](#limitations) for the message.
Run such a playbook with `--runtime distributed`.

## Running Examples

### Basic Execution

```bash
# Navigate to project root
cd /path/to/noetl

# Run HTTP example
./bin/noetl run automation/examples/http_example.yaml --verbose

# Run composition example
./bin/noetl run automation/examples/parent_playbook.yaml --verbose

# Run shell example
./bin/noetl run automation/examples/test_local.yaml --verbose

# Run specific target from shell example
./bin/noetl run automation/examples/test_local.yaml --target list_files --verbose
```

### With Variable Overrides

```bash
# Override workload variables
./bin/noetl run automation/examples/parent_playbook.yaml \
  --set workload.environment=staging \
  --set workload.version=v2.6.0 \
  --verbose
```

### Testing Individual Steps

```bash
# Run just the build step
./bin/noetl run automation/examples/parent_playbook.yaml --target call_build --verbose

# Run just the deploy step
./bin/noetl run automation/examples/parent_playbook.yaml --target call_deploy --verbose
```

## Creating Your Own Examples

### Template Structure

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: my_example
  path: automation/examples/my_example  # Catalog path

workload:
  # Define default variables here
  environment: "development"
  api_url: "http://localhost:8080"

workflow:
  - step: start
    desc: "Entry point"
    next:
      - step: main_task
  
  - step: main_task
    desc: "Main execution step"
    tool:
      kind: shell  # or http, or playbook
      cmds:
        - "echo 'Environment: {{ workload.environment }}'"
    next:
      - step: end
  
  - step: end
```

### Adding to Examples Directory

1. Create YAML file in `automation/examples/`
2. Test locally: `noetl run automation/examples/your_file.yaml --verbose`
3. Document in this guide with explanation
4. Commit to repository

### Example Naming Convention

- `*_example.yaml` - Feature demonstration files
- `*_child.yaml` - Sub-playbooks for composition examples
- `test_*.yaml` - Testing and validation playbooks
- `automation/test.yaml` - Project-specific automation tasks
