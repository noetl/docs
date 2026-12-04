# Workload (inputs)

`workload:` holds the input values for a run.

- It is a YAML mapping; its structure is up to you.
- When an execution starts, the server merges the request's payload over it, key by key
  at the top level: a key in the request replaces the whole value of that key
  (`server/src/handlers/execute.rs`, v3.165.5).
- Templates read it as `{{ workload.key }}`. Each key is also available by its bare
  name, as `{{ key }}`.
- It does not change during the run. Values a run produces go in `ctx` through `set:`.

## Tips

- Use defaults for optional values: `{{ workload.maybe | default('N/A') }}`.
- Keep it small; fetch large data in a step (http, postgres, duckdb).
- Keep types as you mean them (numbers as numbers).
- Do not put secrets here. Use `auth: <credential>` on a tool, or a `keychain:` entry.

## Example

```yaml
workload:
  message: "HTTP to PG demo"
  base_url: "https://api.open-meteo.com/v1"
  gcs_bucket: noetl-demo-19700101
  cities:
    - { name: London, lat: 51.51, lon: -0.13 }
    - { name: Paris,  lat: 48.85, lon:  2.35 }
    - { name: Berlin, lat: 52.52, lon: 13.41 }
```
