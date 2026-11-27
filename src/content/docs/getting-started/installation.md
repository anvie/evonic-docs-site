---
title: Installation
description: How to install and set up Evonic.
---

## Prerequisites

- **git** — the installer clones the release with it
- **Python 3.9 or newer**, including the `venv` module
- **A terminal** on macOS, Linux or WSL
- **An LLM endpoint** — any OpenAI-compatible API, or a local runner you install afterwards
- **Docker** *(optional)* — for isolated `runpy` and `bash` execution (see [Docker Setup](#docker-setup))

If git, Python or the venv module is missing, the installer offers to install it for you: it names the exact command first, then runs it through Homebrew, `apt-get`, `dnf`/`yum`, `pacman`, `zypper` or `apk`.

## Quick Install

Install Evonic in one command:

```bash
curl -fsSL https://evonic.dev/install.sh | bash
```

The script asks before it changes anything. Press Enter to accept the defaults, or see [Unattended install](#unattended-install) to skip the prompts.

:::tip[Prompts work under `curl | bash`]
The installer reads answers from your terminal (`/dev/tty`) rather than the piped script, so the questions still reach you. With no terminal at all — CI, cron — every prompt falls back to its default.
:::

### What the Installer Does

1. **Checks prerequisites** — git, a working Python 3, version 3.9+, and `venv`. Anything missing is offered through the system package manager after the command is shown; if it cannot install it, it tells you what to run and stops.
2. **Picks a version** — the latest stable release tag, unless you set `EVONIC_REF`.
3. **Clones quietly** — `git clone`/`checkout` and `pip` write to a log instead of the screen. You see one line per step, with a live spinner, and the log only when something fails.
4. **Protects what is already there** — an existing `EVONIC_HOME` that is not a git repository is **moved to a timestamped backup** (`~/.evonic.bak-20261127-104500`), never deleted.
5. **Creates the environment** — a virtualenv, the Python requirements, and the evomem memory engine.
6. **Installs the `evonic` command** in `~/.evonic/bin` and offers to add it to your `PATH`.
7. **Runs setup** — a terminal wizard, or starts Evonic and opens the browser wizard.
8. **Offers to start Evonic** and prints a closing card with the URL, a generated password (if you did not set one) and the next commands.

A failed setup no longer aborts the installer. It finishes, shows the card and tells you to run `evonic setup` to retry.

### Unattended Install

Set `EVONIC_YES=1` to take every default: no prompts, `evonic setup --non-interactive`, then start the platform. The admin password is generated and printed.

```bash
curl -fsSL https://evonic.dev/install.sh | EVONIC_YES=1 bash
```

### Install a Branch, a Fork, or Somewhere Else

There are no command-line flags; the installer is configured with environment variables.

| Variable | Effect |
|---|---|
| `EVONIC_HOME` | Install directory (default: `~/.evonic`) |
| `EVONIC_REF` | Install this tag or branch instead of the latest release (e.g. `dev`) |
| `EVONIC_REPO` | Clone from another URL or path — useful for a fork or a local mirror |
| `EVONIC_YES=1` | Unattended mode |

```bash
# A development branch
curl -fsSL https://evonic.dev/install.sh | EVONIC_REF=dev bash

# A fork
curl -fsSL https://evonic.dev/install.sh | EVONIC_REPO=https://github.com/you/evonic.git bash

# A custom directory
curl -fsSL https://evonic.dev/install.sh | EVONIC_HOME=/opt/evonic bash
```

:::note[For tests only]
`EVONIC_NO_MAIN=1` sources the script and defines its functions without running the installer.
:::

### Installing a Specific Release Later

The installer always takes the newest stable tag. To move an existing installation to a specific release, use the updater instead:

```bash
evonic update --tag v1.8.0
```

> **Note:** If you prefer a manual install, see the [Clone and Install](#clone-and-install) section below.

## Clone and Install

If you would rather not pipe a script into bash:

```bash
git clone https://github.com/anvie/evonic.git evonic
cd evonic
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
./evonic setup
```

`evonic setup` writes the configuration and creates the super agent. If you leave the dashboard password empty, it generates one and prints it. Then start the server:

```bash
./evonic start -d
```

### Python Dependencies

| Package | Purpose |
|---|---|
| `flask>=3.0` | Web framework |
| `requests>=2.31` | HTTP client for LLM API |
| `python-dotenv>=1.0.0` | Environment variable loading |

### Optional Dependencies

For the Telegram channel integration (agent platform):

```bash
pip install python-telegram-bot
```

## Docker Setup

The agent tools `runpy` and `bash` execute code inside an isolated Docker container by default (via `DockerBackend`). This sandbox provides filesystem isolation, resource limits, and network restrictions, ensuring agent code runs safely without affecting the host system.

**Prerequisites:** Docker must be installed and the daemon running.

**Build the sandbox image:**

```bash
docker build -t evonic-sandbox:latest docker/tools/
```

The image is built from `docker/tools/Dockerfile` and includes Python 3.11, system utilities (`curl`, `git`, `ripgrep`, `sqlite3`, etc.), and a non-root `devuser` matching the host UID/GID. The host workspace is mounted at `/workspace` and the `runpy_helpers` package is automatically available inside the container.

**Configuration** (in `.env`):

```env
# Docker image name (default)
SANDBOX_IMAGE=evonic-sandbox:latest

# Resource limits
SANDBOX_MEMORY_LIMIT=512m
SANDBOX_CPU_LIMIT=1
SANDBOX_NETWORK=none        # or 'bridge'
SANDBOX_MAX_CONTAINERS=10

# Idle timeout in seconds (containers are destroyed after this)
SANDBOX_IDLE_TIMEOUT=1800
```

> **Note:** If Docker is unavailable, set `sandbox_enabled=0` on the agent to fall back to local subprocess execution (less isolated).

## Install a Local Model Runner (Optional)

### Ollama (Recommended for Beginners)
```bash
# macOS
brew install ollama

# Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows
# Download from https://ollama.com/
```

### llama.cpp (For Edge/CPU-Only)
```bash
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp
cmake -B build
cmake --build build --config Release -j $(nproc)
```

### vLLM (For High-Throughput Production)
```bash
pip install vllm
```

## Verify Installation

```bash
python3 -c "import flask; import requests; print('OK')"
```

## Using the CLI

The `evonic` CLI provides commands for managing the platform. Check available commands with:

```bash
evonic --help
```

The CLI covers server management, agents, skills, skillsets, models, plugins, and schedules. See each section for detailed CLI usage:

- [Plugin Management](/plugins/setup): Install, list, configure plugins
- [Skills](/skills/skills/): Install, enable, and manage skills
- [Creating Agents](/agents/creating-agents): Create and manage agents
- [Local Models](/local-models/overview): Manage LLM model configurations
- [Skillsets](/skills/skillsets): Apply agent templates
- [Scheduler](/scheduler/scheduler): Create scheduled jobs

## Starting the Server

Start the Evonic Flask server:

```bash
evonic start [--port PORT] [--host HOST] [--debug] [-d]
```

| Flag | Required | Description |
|------|----------|-------------|
| `--port` | No | Port number (default: from config or 8080) |
| `--host` | No | Host to bind (default: `0.0.0.0`) |
| `--debug` | No | Enable debug mode |
| `-d, --daemon` | No | Run in the background. Without it, the server runs in the foreground |

**Examples:**

```bash
# Start in the background on the default port
evonic start -d

# Start in the background on a custom port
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

:::note[It always gives you a way in]
If the installation has no admin password yet, `evonic start` generates one, prints it and saves it to `data/initial_admin_password` before the server starts. Change it later with `evonic pass` — no restart needed.
:::

### The startup banner

*Introduced in v1.8.0.*

Running `evonic` with no command, or `evonic start` in the foreground, opens with the mascot and wordmark in a gradient that changes by weekday, followed by a status card:

```
Evonic v1.8.0                                     ● running
http://localhost:8080
────────────────────────────────────────────────────────────
tip  evonic chat · talk to an agent right in the terminal
```

The card shows the version, whether the server is running (and at which URL, or how to start it) and one real command as the tip of the day. In a narrow terminal you get the wordmark alone; when the output is piped, the banner is plain text.

### Stopping the Server

```bash
evonic stop
```

### Checking Status

```bash
evonic status
```

**Output (running):**

```
Server is running (PID: 12345)
Port: 8080
URL: http://localhost:8080
```

### Updating the Server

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

## Next Steps

- [Configure your LLM endpoint](/getting-started/configuration)
- [Set up a local model](/local-models/overview)
- [Create your first agent](/getting-started/quickstart)

