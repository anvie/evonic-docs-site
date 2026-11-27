---
title: MCP Client Integration
description: Integrating Evonic with the Model Context Protocol (MCP).
---

# MCP Client Integration

Evonic v1.0.0 introduces native support for the **Model Context Protocol (MCP)**. MCP is an open standard that allows AI agents to connect to external servers that provide tools, prompts, and resources in a standardized way.

## What is MCP?

Instead of writing a custom plugin for every single service you want an agent to access, MCP allows you to connect Evonic to an **MCP Server**. This server acts as a gateway to a specific set of capabilities (e.g., a GitHub MCP server provides tools to read issues and create PRs).

## How it Works in Evonic

Evonic acts as an **MCP Client**. When you connect an agent to an MCP server, the agent automatically discovers all available tools and resources provided by that server.

### Connection Flow
1. **Configuration**: You provide the MCP server's endpoint and authentication (e.g., an API key or a local command).
2. **Discovery**: Upon startup, Evonic queries the MCP server for its `list_tools` and `list_resources` manifest.
3. **Integration**: The discovered tools are dynamically injected into the agent's toolset, appearing just like native Evonic tools.
4. **Execution**: When the agent calls an MCP tool, Evonic forwards the request to the MCP server, receives the result, and feeds it back into the conversation.

## Configuring MCP Servers

MCP servers live in the **MCP Client** plugin. Enable the plugin, then edit its `MCP_SERVERS` setting — a JSON object that maps a server **name** to its configuration. You can also reach it from **Agent Detail → Tools**, but the plugin settings page is the canonical place.

### Local server (stdio)

```json
{
  "claude-code": {
    "command": "claude",
    "args": ["mcp", "serve"],
    "env": {},
    "cwd": "/path/to/project",
    "enabled": true
  }
}
```

| Key | Required | Meaning |
|-----|----------|---------|
| `command` | yes | Executable to spawn |
| `args` | no | Extra arguments |
| `env` | no | Environment overrides |
| `cwd` | no | Working directory for the server |
| `enabled` | no | `false` disables the entry without deleting it |

For the `claude-code` preset, **set `cwd`** — it is the directory Claude Code operates in.

### Remote server (Streamable HTTP)

*Introduced in v1.7.0.*

A remote server takes a `url` instead of a `command`, plus any `headers` it needs:

```json
{
  "demo-deck": {
    "url": "https://deck.example/mcp",
    "headers": {"Authorization": "Bearer nwd_..."},
    "enabled": true
  },
  "claude-code": {
    "command": "claude",
    "args": ["mcp", "serve"],
    "cwd": "/srv/project"
  }
}
```

Local and remote servers can be mixed in one object. Nothing else changes: the same three tools work against both transports.

### How the HTTP transport behaves

- Messages are **POSTed** with your configured headers.
- The `Mcp-Session-Id` returned by `initialize` is **reused** for later calls, and re-established **once** if the server forgets it (a `404`).
- Replies may be plain **JSON** or an **SSE stream**; pings are answered so the stream stays alive.
- A browser `User-Agent` is sent, so a Cloudflare-fronted server no longer rejects the request with `1010`.
- One session per server, opened on first use and re-opened if it is lost.
- Text content only — an image in a tool result shows up as `[image content omitted]`.

:::note[Tool listings are compact by default]
A server with 30+ tools returns tens of thousands of characters if every raw schema is included, and the runtime would truncate the tail — leaving the agent guessing tool names. `mcp_list_tools` therefore lists each tool as a name, a short description and a signature such as `deck_id:string!, title:string?` (`!` required, `?` optional, `mode[a|b]` allowed values). Pass `filter="illustration"` to get full schemas for matching tools, `include_schema=true` for a small toolset, or `names_only=true` when you only need names.
:::

## Discovery and tools

Evonic exposes three agent tools once the plugin is enabled:

| Tool | What it does |
|------|--------------|
| `mcp_list_servers` | Lists configured, enabled servers and their transport. Reads config only — nothing starts. |
| `mcp_list_tools(server?, …)` | Lists a server's tools, compactly by default. |
| `mcp_call(server, tool, arguments, timeout_sec?)` | Invokes a tool and returns its text output. |

Assign them in the agent's tool settings. Server subprocesses spawn lazily on first use, are shared across agents, stay alive between calls, restart if they die, and are terminated when Evonic exits.

## Benefits of MCP Integration

- **Ecosystem Access**: Instantly use any tool built by the MCP community without waiting for an official Evonic plugin.
- **Centralized Tooling**: Manage tools on a remote server and update them without needing to restart or reconfigure your agents.
- **Interoperability**: Switch between different LLMs while keeping the same set of standardized MCP tools.

## Security Note
MCP servers can provide powerful tools. Always review the tool manifest of an MCP server before connecting it to a high-privilege agent. Use the **restricted mode** for channels that use MCP tools to ensure only authorized users can trigger them.

