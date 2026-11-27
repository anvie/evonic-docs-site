---
title: Server Management
description: CLI commands for managing the Evonic platform server.
---

Commands for starting, stopping, checking status, and viewing logs of the Evonic Flask server.

## `evonic start`

Start the Flask server.

```bash
evonic start [--port PORT] [--host HOST] [--debug] [-d]
```

| Flag | Required | Description |
|------|----------|-------------|
| `--port` | No | Port number (default: from config or 8080) |
| `--host` | No | Host to bind (default: `0.0.0.0`) |
| `--debug` | No | Enable debug mode |
| `-d, --daemon` | No | Run the server in the background. Without it, the server runs in the foreground |

**Example:**

```bash
# Start in the background
evonic start -d

# Start on a custom port
evonic start -d --port 9000

# Run in the foreground with debug mode
evonic start --debug
```

**Output (background):**

```
Server started in background (PID: 12345)
Host: 0.0.0.0
Port: 8080
URL: http://localhost:8080
```

*New in v1.8.0:* if the installation has a super agent but no admin password, `evonic start` generates one, prints it in a card and saves it to `data/initial_admin_password` (mode `0600`). A dashboard can no longer come up with no way to sign in. A fresh installation without a super agent is left to the setup wizard, which asks for a password itself.

A foreground start also prints the [startup banner](/getting-started/installation#the-startup-banner) with the version, server state, URL and a tip of the day.

## `evonic pass`

Set or change the dashboard password.

```bash
evonic pass
```

**If a password is already set**, it asks whether to change it, verifies the current password, then asks for the new one twice. **If none is set**, it goes straight to the new password.

- The minimum length is **6 characters**.
- The new hash is written to `.env` and applies **at the next sign-in** — a running server re-reads it, so no restart is needed. (Before v1.8.0 you had to restart.)
- It removes `data/initial_admin_password`, because that file only exists to hand over a generated password.

**Example:**

```bash
$ evonic pass
Admin password is already configured.
Change password? [y/N]: y
Current password:
New password:
Confirm password:
Password changed successfully.

The server is running (PID 12345); the new password applies at the next sign-in.
```

## `evonic stop`

Stop the running server.

```bash
evonic stop
```

**Example:**

```bash
evonic stop
```

**Output:**

```
Sending SIGTERM to server (PID: 12345)...
Server stopped (PID: 12345)
```

## `evonic status`

Check if the server is running.

```bash
evonic status
```

**Example:**

```bash
evonic status
```

**Output (running):**

```
Server is running (PID: 12345)
Port: 8080
URL: http://localhost:8080
```

**Output (not running):**

```
Server is not running (no PID file)
```

## `evonic update`

Check for and apply updates from the Git remote. See the [Update System guide](/agents/self-update) for a detailed explanation.

```bash
evonic update [--check] [--tag TAG] [--rollback] [nightly]
```

| Flag | Description |
|------|-------------|
| `--check` | Fetch tags and report what is available: no update is applied |
| `--tag TAG` | Update to a specific tag (e.g. `--tag v0.9.0`) |
| `--rollback` | Roll back to the previous state via git reflog |
| `nightly` | Track `origin/main` instead of release tags |

No setup required — the update runs directly using git operations on the repository.

**Examples:**

```bash
# Check what version is available
evonic update --check

# Update to the latest release
evonic update

# Update to a specific tag
evonic update --tag v1.3.0

# Roll back to the previous release
evonic update --rollback

# Track the nightly/main channel
evonic update nightly
```

**See also:** [Update System guide](/agents/self-update)

---

## Next Steps

- [Agent Management](/cli/agents)
- [Skill Management](/cli/skills)
