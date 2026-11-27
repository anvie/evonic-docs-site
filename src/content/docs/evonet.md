---
title: "Evonet: Tunnel Workplace Connector"
description: A lightweight Go binary that connects any device to Evonic over WebSocket, enabling remote agent execution without SSH or a public IP.
---

**Evonet** is a lightweight Go binary that runs on a target device and connects it to an Evonic server over WebSocket. Once connected, agents can execute bash scripts, Python code, and file operations on that device: without SSH, port forwarding, or a public IP address.

It's the backend for **Tunnel Workplaces**. See [Workplaces](/agents/workplaces) for the Evonic-side setup.

![Evonet GUI on macOS](/img/evonet-gui-mac.jpg)

## How It Works

```
Agent (Evonic server) ──── WebSocket (outbound) ──── Evonet (your device)
                                                             │
                                                      bash / python / files
```

Evonet makes the connection *outbound* from the device, so the device needs no open inbound ports. Any device that can reach the Evonic server URL works: home networks, corporate firewalls, cloud VMs, Raspberry Pis.

## Installation

### Download a pre-built binary

Download the binary for your platform from the Evonic releases page:

```bash
# Linux (amd64)
curl -L https://your-evonic-server/releases/evonet-linux-amd64 -o evonet
chmod +x evonet
sudo mv evonet /usr/local/bin/
```

### Build from source

Requires Go 1.21+.

```bash
git clone https://github.com/anvie/evonic
cd evonet/
make build           # current platform
make build-linux     # Linux amd64
make build-macos       # macOS arm64 + amd64
make build-windows     # Windows amd64
make build-gui-macos   # macOS GUI app (.app bundle) — requires fyne CLI
```

### Release archives

*Introduced in v1.5.0.*

The Makefile also ships **release archive targets** that package the CLI as ZIP archives (plus SHA-256 checksums) into `dist/`:

```bash
make release         # CLI archives for every platform + dist/checksums.txt
make release-all     # everything in release, plus the macOS GUI app bundle (run on macOS)
```

Individual archives can be built on their own: `release-linux-amd64`, `release-linux-arm64`, `release-macos` (both architectures), `release-windows-amd64`, and `release-gui-macos`. Run `release-checksums` at any time to regenerate `dist/checksums.txt` for the archives already present.

## Quick Start

**1. Pair with your Evonic server**

In the Evonic UI, open a Tunnel Workplace → click **Generate Pairing Code** → copy the 6-character code.

On the device:

```bash
evonet pair --code X7KQ2M --server https://your-evonic-server.com
```

**2. Connect**

```bash
evonet run    # auto-reconnect (recommended)
```

The Workplace status in the UI turns green. Agents assigned to this Workplace can now run commands on the device.

## Auto-register with a Join Token

*Introduced in v1.7.0 — Evonet 1.3.0.*

Pairing codes are fine for one device you are setting up by hand. For a fleet — or a device you cannot reach a browser from — a **join token** lets the device enroll itself.

### 1. Turn it on

In **System Settings**, enable **Evonet Join Token**. Evonic generates a global token (`ejt_…`) you can copy or regenerate.

While the toggle is off, `/api/connector/join` refuses every request, so the feature is fully closed by default.

### 2. Join from the device

```bash
evonet join --server https://your-evonic-server.com --token ejt_xxx
evonet run
```

| Flag | Description |
|------|-------------|
| `--server <URL>` | Evonic server URL (or `EVONET_SERVER`) |
| `--token <TOKEN>` | Join token from System Settings (or `EVONET_JOIN_TOKEN`) |
| `--name <NAME>` | Workplace name; defaults to the device hostname |
| `--workdir <PATH>` | Working directory for this node |

Environment variables are accepted so the token never appears in the process list. The join writes the connector token, workplace id and name into `~/.evonet/config.yaml`, so `evonet run` connects without further flags.

### 3. One-line install

Downloads the matching release binary, verifies its checksum, joins, and installs a systemd (Linux) or launchd (macOS) service:

```bash
curl -fsSL https://raw.githubusercontent.com/anvie/evonic/main/evonet/scripts/install.sh \
  | sh -s -- --server https://your-evonic-server.com --token ejt_xxx
```

Missing values are prompted for when a terminal is available. For automation, pass `--yes` and set `EVONET_SERVER` / `EVONET_JOIN_TOKEN`. Other options: `--name`, `--workdir`, `--version <tag>`, `--no-service`.

### Re-joining and re-binding

Every Evonet keeps a persistent **device id** in `~/.config/evonet/device_id`. Joining again from the same device **re-binds the existing workplace** instead of creating a duplicate — so a rebuilt machine or a re-run installer lands on the same Workplace with the same path.

Regenerating the token does **not** disconnect workplaces that already joined; it only stops new devices using the old token.

:::caution[Treat the token as a credential]
Anyone holding the join token can create a workplace on your server. Keep it out of shell history and process lists (use the environment variables), rotate it when a device is retired, and switch the toggle off when you are not enrolling.
:::

## Commands

```
evonet join    --token <TOKEN> --server <URL>  Auto-register with a join token (v1.7.0)
evonet pair    --code <CODE> --server <URL>   Pair with Evonic server
evonet start                                  Connect (exits on disconnect)
evonet run                                    Connect with auto-reconnect
evonet status                                 Show pairing status
evonet unpair                                 Clear credentials
```

### Options for `start` / `run`

```
--config <path>    Config file (default: ~/.evonet/config.yaml)
--server <url>     Override server URL
--token  <token>   Override connector token
--workdir <path>   Override working directory
```

## GUI Improvements

*Introduced in v0.5.0.*

The Evonet GUI has been enhanced for a better user experience:

- **Clear button** — a Clear button in the toolbar lets you clear the current output without restarting the application (#343)
- **Version in window title** — the Evonet version number is now displayed in the application window title, making it easy to verify which version is running
- **macOS metadata** — a `FyneApp.toml` configuration file provides proper macOS app metadata (app name, version, icon) when building for macOS

## GUI (v1.5.6)

*Updated in v1.5.6.*

The Evonet GUI was streamlined further:

- **Single Portal card** — the GUI now shows a single Portal card with **Workplace** and **Path** panels, plus an icon per workplace kind. Instead of several cards, you see at a glance which workplace is connected and which path it maps.
- **Lighter GUI** — removed idle polling so the GUI does no work when nothing is happening. It also cancels in-flight dials on shutdown and prevents UI stalls when switching servers.

## Configuration

Config is resolved in priority order (highest wins):

1. CLI flags
2. `~/.evonet/config.yaml` (written by `evonet pair`)
3. Config embedded in the binary

```yaml
# ~/.evonet/config.yaml
server_url: https://your-evonic-server.com
connector_token: tok_abc123...
workplace_id: workplace_xyz
workplace_name: My Server
workspace_path: /home/user/workspace
```

## Running as a Service

### systemd (Linux)

```ini
# /etc/systemd/system/evonet.service
[Unit]
Description=Evonet Tunnel Workplace Connector
After=network.target

[Service]
ExecStart=/usr/local/bin/evonet run
Restart=on-failure
RestartSec=5
User=ubuntu

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now evonet
```

### macOS (launchd)

```xml
<!-- ~/Library/LaunchAgents/com.evonic.evonet.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>com.evonic.evonet</string>
  <key>ProgramArguments</key>
  <array><string>/usr/local/bin/evonet</string><string>run</string></array>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
</dict>
</plist>
```

```bash
launchctl load ~/Library/LaunchAgents/com.evonic.evonet.plist
```

## Embedding Config in the Binary

For distributing a pre-configured Evonet binary (e.g., to a teammate or a server):

```bash
# 1. Create config.json
cat > config.json << 'EOF'
{
  "server_url": "https://your-evonic-server.com",
  "connector_token": "tok_abc123...",
  "workplace_id": "workplace_xyz",
  "workspace_path": "/home/user/workspace"
}
EOF

# 2. Build and embed
cd evonet/
make embed CONFIG=../config.json

# 3. Distribute the 'evonet' binary: it auto-connects on 'evonet run'
```

The JSON config is appended after the binary using a magic marker. It can still be overridden by `~/.evonet/config.yaml` or CLI flags.

## Security Notes

- The connector token is equivalent to a password: protect `~/.evonet/config.yaml` with `chmod 600`.
- Pairing codes expire after 5 minutes. They cannot be reused.
- `exec_bash` and `exec_python` run with the OS privileges of the `evonet` process. Run Evonet as a dedicated least-privilege user.
- All traffic flows over the WebSocket connection authenticated by the connector token (no additional auth per request).

## See Also

- [Workplaces: Execution Environments](/agents/workplaces): create and manage Workplaces in the Evonic UI
- [Configuration Reference](/reference/configuration): server-side connector settings

