---
sidebar_position: 20
slug: /reference/recreate-noetl-schema
---

# Recreate NoETL Schema

This option allows you to fully recreate the NoETL database schema from scratch using the automation playbook. This is useful for development, testing, or resetting the environment.

## Command

Run the following command from the root of a [noetl/ops](https://github.com/noetl/ops) checkout (the playbook is `automation/setup/rebuild_schema.yaml` there):

```bash
PGPASSWORD=demo noetl run automation/setup/rebuild_schema.yaml
```

- `PGPASSWORD=demo` sets the database password for the demo user
- `noetl run` executes the NoETL CLI
- `automation/setup/rebuild_schema.yaml` is the playbook that rebuilds the schema

## Notes
- This will drop and recreate all NoETL system tables in the target database.
- Only use in development or test environments. **Do not run in production.**
- Playbook path: `automation/setup/rebuild_schema.yaml`

## Related Topics
- [Database Management](../cli/usage.md#database-management)
- [Local Development Setup](../development/local_dev_setup)
