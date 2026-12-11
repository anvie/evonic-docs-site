---
title: Plugins
description: "Plugin system: event-driven extensions for the Evonic platform."
sidebar:
  order: 4
---

Plugins are event-driven extensions that respond to platform events (like `message_received`, `turn_complete`, or `message_sent`). They run automatically when triggered and can send notifications, process data, or integrate with external services. A plugin is a directory under `plugins/` containing a manifest (`plugin.json`) and a handler (`handler.py`), with optional Flask routes via `routes.py`.

## Reloading a plugin without a restart

*Introduced in v1.9.0.*

While you are developing or tuning a plugin, restarting the whole server for every handler edit gets old. `evonic plugin reload` swaps one plugin's module in the **running** server:

```bash
evonic plugin reload my_plugin
```

What happens:

- The CLI first calls the server (`POST /api/plugins/<id>/reload`, authenticated with the local CLI token) so the **server's** loaded module is the one replaced.
- If no server is running, it says so and reloads in the CLI process instead: `Evonic server is not running; reloading in this process only.`
- On success it prints `Plugin reloaded in running server: my_plugin`.

Reloading only in the CLI process would leave the server running the old code — which is exactly the mistake the server-first call avoids.

### Stale plugins warn you

Every 60 seconds Evonic compares each plugin handler's file time with the time it recorded when the plugin was loaded. If a file changed since then, it logs **one warning** for that edit. So an edited plugin is visibly stale in the log instead of silently running old code — until you reload it.

### `reload` versus `hotreload-enable`

These sound similar and do different things:

| Command | What it does | When to use it |
|---|---|---|
| `evonic plugin reload <id>` | Unloads and loads that plugin **once**, right now | After an edit, when you want the change live immediately |
| `evonic plugin hotreload-enable <id>` | Starts **watching** the plugin's files and reloads it automatically when they change | While actively editing, so you can stop running a command after every save |
| `evonic plugin hotreload-enable` (no id) | Turns watching on globally | Broad development sessions |
| `evonic plugin hotreload-disable <id>` | Stops watching one plugin (or all, with no id) | When you are done developing |
| `evonic plugin hotreload-status` | Shows what is being watched and what is pending | Checking why a change has not appeared |

**Rule of thumb:** one edit you want live → `reload`. A session of edits → turn hot reload on, then `reload` only if you want to force it.

### When a reload is enough — and when it is not

A reload is enough when you changed:

- `handler.py` (the event handler)
- a tool module under `backend/tools/`
- `plugin.json` metadata that does not change how the plugin is wired

Restart the server when you changed:

- **`routes.py`** — Flask route registrations are not re-bound by a reload, so new or renamed endpoints need a restart.
- anything that touches the **database schema** or a migration.
- a **shared module** that other plugins import — those keep their own already-imported copy.

If a reload fails, the CLI reports the server's message (`Error: server could not reload plugin (500): ...`) and the old module stays in place, so you are never left with a half-loaded plugin.

:::tip[Reload does not forget state]
A reload swaps the code, not the data. Plugin settings, database tables and stored config survive it — which is what you want after an edit.
:::

## Exporting

*Changed in v1.8.0.*

A plugin exports as `<id>-<version>.zip` (`<id>.zip` when the manifest has no version). The archive is rebuilt from the plugin directory and skips `.git`, `node_modules`, `.log` files, compiled `.pyc` and dot-files, so it carries code and manifest only — never credentials or build artefacts. See [Plugins: Export a Plugin](/plugins/setup#export-a-plugin).

For complete documentation: [Plugins: Full Reference](/plugins), [Events](/system/events), [Plugin SDK](/plugins/sdk), [Best Practices](/plugins/best-practices), and [Troubleshooting](/plugins/troubleshooting).

