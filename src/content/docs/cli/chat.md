---
title: Terminal Chat Room
description: Chat with an agent straight from your terminal with `evonic chat`.
---

# Terminal Chat Room

`evonic chat <agent-id>` opens a chat room right in your terminal. It is the same agent you talk to in the web dashboard, with the same tools, memory and sessions — just without the browser.

```bash
evonic chat siwa
```

:::caution[Renamed in v1.8.0]
This command used to be `evonic terminal`. The old name is gone, so any script or shell alias that still calls `evonic terminal` needs updating to `evonic chat`.
:::

## Before you start

You need three things:

1. **A running server.** The chat room is a client, not a second server:

   ```bash
   evonic start -d
   ```

2. **An interactive terminal.** `evonic chat` refuses to run when its input is piped or redirected, because it needs a real prompt.
3. **The agent's ID.** Find it with:

   ```bash
   evonic agent list
   ```

The terminal UI uses `rich` and `prompt_toolkit`, which ship with Evonic's requirements. If either is missing the command tells you exactly what to install:

```bash
pip install rich prompt_toolkit
```

## Starting a session

```bash
evonic chat siwa
```

The header confirms who you are talking to and where the session lives:

```
┌──────────────────────────────────────────────────────────┐
│ Siwa  (siwa)                                             │
│ model Kimi K2 · session 4f2a91c0                         │
│ Enter send · Alt+Enter newline · /help · Ctrl+C stop     │
└──────────────────────────────────────────────────────────┘
```

The **model** line shows the display name of the model the agent will use — its own model if it has one, otherwise the global default. That way you can tell at a glance which model is answering, without opening the dashboard.

The session is opened for you and the last few turns are printed under an `earlier` rule, so the conversation does not start cold.

## What the room renders

- **Replies as Markdown** — headings, lists, tables, links and fenced code blocks all render properly instead of arriving as raw text.
- **Tool calls as one-liners** — each call shows a ✓ or ✗, the tool name, a short argument summary and a short preview of the result.
- **Live streaming** — text appears as the model produces it, with a spinner, elapsed time and the number of tool calls so far. When the turn ends, the reply gets a footer like `4.2s · 2 tool calls`.
- **A bottom toolbar** with the agent name, model and session, so it stays visible while you scroll.

## Keyboard and local commands

| Key or command | What it does |
|---|---|
| `Enter` | Send the message |
| `Alt+Enter` | Insert a newline instead of sending |
| `Ctrl+C` | Stop the running turn (press again to stop waiting) |
| `Ctrl+D` | Leave the chat |
| `/help` | List the local commands |
| `/approve` | Approve the pending tool call |
| `/reject` | Reject the pending tool call |
| `/exit`, `/quit` | Leave the chat |

Any other `/command` is sent to the agent and handled there — `/model`, `/clear` and the rest keep working exactly as they do in web chat.

## Turns that started somewhere else

An agent can be busy with a turn you did not start here: a message arriving on Telegram, another agent messaging it, or a run triggered by a schedule. The chat room stays useful in that case.

While your prompt is idle, it renders those turns as they happen:

- an incoming message as `◀ sender  text`
- `… responding` when the turn begins
- tool lines as tools run
- the reply when it finishes

When you send your own message, the room takes over and renders that turn normally. A reply that was already streamed is **not printed a second time** at the end of the turn, so you never read the same answer twice.

## Approvals

When a tool call trips the safety checker, the room shows a panel with the tool, its arguments and the reasons, then asks `Approve? [y/N]`. Answer `y`, `yes` or press Enter for no.

If the approval was raised by a turn that started elsewhere (the panel did not come from your prompt), the warning line tells you and you can answer with `/approve` or `/reject` at the prompt instead.

## Sessions, identity and history

- Each terminal user gets a `cli_<os-user>` identity, so your terminal conversations are attributed to you and stay separate from web sessions.
- History from that session is shown when you connect, limited to the last 12 entries.
- Leaving with `Ctrl+D` or `/exit` does not delete anything — the session and its messages remain in the dashboard.

:::note[`ask_user` is unavailable here]
The terminal chat cannot render an interactive question card yet, so `ask_user_question` returns an `unavailable` result in a `cli_` session instead of blocking the turn forever. The agent is told to ask in plain text and continue, which you answer in the next message.
:::

## How it connects

The chat room is a thin client of the running server. It reuses the same web chat endpoints — send, history, session, approve and stop — plus the realtime SSE stream for live events. Nothing is written to a second database.

Authentication is local and needs no login:

- The CLI sends a Bearer token derived from `SECRET_KEY` (an HMAC of `evonic-cli`), so the server and the CLI agree without storing extra state.
- The server accepts that token **only** on the chat routes: `/api/agents/<id>/chat`, `/api/agents/<id>/chat/session`, `/api/agents/<id>/chat/approve`, `/api/realtime/stream` and `/api/sessions/<id>/stop`. On any other endpoint it is just an unknown credential.
- Because the token is derived from `SECRET_KEY`, changing `SECRET_KEY` also changes the token; restart the server and reconnect.

## A worked session

```
$ evonic chat ops_bot
┌───────────────────────────────────────────────┐
│ Ops Bot  (ops_bot)                            │
│ model Qwen3 32B · session 9c1f0ab2             │
│ Enter send · Alt+Enter newline · /help · ...   │
└───────────────────────────────────────────────┘

❯ how much disk is left on the build server?

  ✓ bash(cmd=df -h /)  → Filesystem Size Used Avail Use% Mounted on …
Ops Bot
  The root volume has 41 GB free of 80 GB (49% used).

  Two log directories are the biggest consumers:
  - /var/log/evonic — 6.2 GB
  - /var/log/journal — 2.8 GB

  4.1s · 1 tool call

❯ which log directory is the biggest?

  ✓ bash(cmd=du -sh /var/log/* | sort -h | tail -3)  → 2.8G /var/log/journal …
Ops Bot
  `/var/log/evonic` is the largest at 6.2 GB, then `/var/log/journal`
  at 2.8 GB. Everything else is under 500 MB.

  2.3s · 1 tool call

❯ /exit
Bye.
```

## Troubleshooting

| Message | Why | Fix |
|---|---|---|
| `Error: evonic chat needs an interactive terminal.` | Input is piped, or you ran it from cron/CI | Run it from a real terminal |
| `Error: Evonic server is not reachable at http://localhost:8080.` | The server is stopped or on another port | `evonic start -d`, or check the port |
| `Error: agent 'x' not found.` followed by a list | Wrong agent ID | Use an ID from the printed list |
| `Error: missing dependencies.` | `rich`/`prompt_toolkit` are absent | `pip install rich prompt_toolkit` |
| `Authentication rejected by server.` | The token no longer matches (for example after changing `SECRET_KEY`) | Restart Evonic and reconnect |

## Related

- [Server Management](/cli/server) — start, stop and update the server the chat room talks to
- [Agent Messaging](/agents/agent-messaging) — agents that answer each other, not just you
- [Tools](/agents/tools) — what the agent can do from a turn
