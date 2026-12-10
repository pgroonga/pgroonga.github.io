---
title: "pgroonga.enable_plugins parameter"
upper_level: ../
---

# `pgroonga.enable_plugins` parameter

Since 4.1.1.

## Summary

`pgroonga.enable_plugins` parameter controls whether the [`plugins` index option][create-index-using-pgroonga-custom-plugins] is available or not.

Plugins can execute arbitrary code. If you provide PGroonga to non-superusers, such as a multi-tenant service, you may want to set `off` to this parameter.

The default is `on` for backward compatibility.

If this parameter is `off`, `CREATE INDEX ... WITH (plugins = '...')` and `ALTER INDEX ... SET (plugins = '...')` report an error. Existing indexes that use the `plugins` index option still work and can be rebuilt by `REINDEX`.

Only superusers can change this parameter.

Note that this parameter doesn't restrict registering plugins by [`pgroonga_command` function][pgroonga-command]. See [Security][pgroonga-command-security] for it.

## Syntax

In SQL:

```sql
SET pgroonga.enable_plugins = boolean;
```

In `postgresql.conf`:

```text
pgroonga.enable_plugins = boolean
```

`boolean` is a boolean value. There are some literals for boolean value such as `on`, `off`, `true`, `false`, `yes` and `no`.

## Usage

Here is an example configuration to disable the `plugins` index option:

```text
pgroonga.enable_plugins = off
```

You can also use `ALTER SYSTEM` instead of editing `postgresql.conf`:

```sql
ALTER SYSTEM SET pgroonga.enable_plugins = off;
SELECT pg_reload_conf();
```

## See also

  * [`plugins` index option][create-index-using-pgroonga-custom-plugins]

  * [`pgroonga_command` function][pgroonga-command]

[create-index-using-pgroonga-custom-plugins]:../create-index-using-pgroonga.html#custom-plugins

[pgroonga-command]:../functions/pgroonga-command.html

[pgroonga-command-security]:../functions/pgroonga-command.html#security
