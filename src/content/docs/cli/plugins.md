---
title: Plugin Management
description: CLI commands for managing Evonic plugins.
---

Plugins are event-driven extensions that respond to platform events. Commands for listing, installing, and uninstalling plugins.

## `evonic plugin list`

List all installed plugins.

```bash
evonic plugin list
```

**Output:**

```
ID             Name             Version  Status   Events
----------------------------------------------------------
kanban         Kanban           1.0.0    enabled       3
session-recap  Session Recap    1.0.0    enabled       1
```

## `evonic plugin install <source>`

Install a plugin from a zip file or directory.

```bash
evonic plugin install <source>
```

**Example:**

```bash
# Install from zip file
evonic plugin install ./my-plugin.zip

# Install from directory
evonic plugin install ./my-plugin/
```

**Output:**

```
Plugin installed: My Plugin (my_plugin) v1.0.0
```

## `evonic plugin uninstall <plugin_id>`

Uninstall a plugin by its ID. System plugins cannot be uninstalled.

```bash
evonic plugin uninstall my_plugin
```

**Output:**

```
Plugin uninstalled: my_plugin
```

## `evonic plugin reload <plugin_id>`

*Introduced in v1.9.0.*

Reload one plugin inside the **running** server, without restarting Evonic. Useful while developing a plugin.

```bash
evonic plugin reload my_plugin
```

**What it does:**

1. Calls the running server's `POST /api/plugins/<id>/reload` with the local CLI token, so the server's loaded module is the one replaced.
2. Falls back to an in-process reload when no server is running.

**Output:**

```
Plugin reloaded in running server: my_plugin
```

With no server running:

```
Evonic server is not running; reloading in this process only.
Plugin reloaded: my_plugin
```

**Errors:**

```
Error: server could not reload plugin (404): Plugin 'my_plugin' not found
```

A failed reload leaves the old module loaded, so the plugin keeps working with its previous code.

:::tip[Reload vs hot reload]
`reload` does it once, now. `hotreload-enable` watches the files and reloads automatically. See [Plugins: Reloading a plugin](/system/plugins#reloading-a-plugin-without-a-restart).
:::

## `evonic plugin hotreload-enable [plugin_id]`

*Introduced in v1.9.0 alongside `reload`.*

Start watching a plugin — `.py`, `.json`, `.yaml` and `.md` files — and reload it when they change.

```bash
evonic plugin hotreload-enable my_plugin   # watch one plugin
evonic plugin hotreload-enable             # enable globally
```

## `evonic plugin hotreload-disable [plugin_id]`

Stop watching a plugin, or all of them.

```bash
evonic plugin hotreload-disable my_plugin
evonic plugin hotreload-disable
```

## `evonic plugin hotreload-status`

Show which plugins are being watched and which reloads are pending.

```bash
evonic plugin hotreload-status
```

## Next Steps

- [Server Management](/cli/server)
- [CLI Overview](/cli/server)

