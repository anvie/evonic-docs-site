---
title: Tools
description: "Runpy and Bash: tools for executing code and shell commands in an isolated environment."
---

Runpy and Bash are tools that allow agents to execute Python code and shell commands. They're designed to be safe and isolated, with multiple layers of protection against dangerous operations.

## Prerequisites

The `runpy` and `bash` tools run inside an isolated Docker container by default. Before using these tools, build the sandbox image:

```bash
docker build -t evonic-sandbox:latest docker/tools/
```

If Docker is unavailable, set `sandbox_enabled=0` on the agent to fall back to local subprocess execution (less isolated). See the [Docker Setup guide](/getting-started/installation#docker-setup) for full configuration options.

## Runpy Tool

The Runpy tool executes Python code in an isolated environment. It provides a sandboxed Python interpreter where agents can run scripts, test code, and perform computations.

## Bash Tool

The Bash tool executes shell commands in an isolated container. It allows agents to run any shell command, but with safety restrictions to prevent damage.

### Long waits

*Changed in v1.8.0. The polling guard replaced the sleep-only rule in v1.9.0.*

`bash` is for work that finishes. A turn parked on a command that never returns helps nobody, so two guards catch it.

- **A long-running command is not run directly.** The long-running guard answers with the exact wrapper script to run instead: the command goes into tmux, screen or `nohup`, gets a log file, and returns a `job_id`.
- **Anything that waits inline is rejected.** The polling guard rejects a script whose *worst case* inline wait is above **10 seconds**.

#### Polling guard

This is a performance control, not a security rule: it fires for **every** agent, including super agents and agents with the Safety Checker off. You can turn it off with the `polling_guard_enabled` toggle in **System › Settings**, or force-disable it with the `POLL_GUARD_DISABLED=1` environment variable.

These are all rejected:

| Pattern | Why |
|---|---|
| `sleep 30`, `sleep 2m`, `sleep 1h`, `sleep infinity` | A single wait longer than 10 seconds |
| `for i in $(seq 1 25); do check; sleep 9; done` | Loop waits are multiplied: 25 × 9 = **225 s** |
| Nested loops containing `sleep` | Nested loops multiply |
| `while ...; do ...; sleep 2; done` | An unknown iteration count counts as unbounded |
| `sleep 5; check; sleep 6` | Separate sleeps that add up past 10 seconds |
| `sleep $DELAY` | An unevaluable duration (this closes an easy bypass) |

Still allowed: **a single short wait** (`sleep 9` or less) followed by **one** capture call, which is the official fallback when `monitor` is not assigned to the agent.

The rejection is explicit about what to do instead:

```text
REJECTED: Polling wait detected — <reason>. Do NOT retry it, it will be rejected again.

Do not block the turn to wait for an operation. Use the `monitor` tool instead — it
checks in the background and notifies you exactly once when the condition is met:
- Background job from a previous bash call: monitor(action="attach", target={"job_id": "<job_id>"}, when={"on_exit": true})
- Log file completion: monitor(action="attach", target={"log_file": "/path/to/file.log"}, when={"log_match": "DONE"})
- Health/condition check: monitor(action="attach", when={"shell": "<command that exits 0 when ready>"})
```

#### The poll budget

The per-script check is stateless, so a script could still chain legal single peeks into a loop. A session may therefore make at most **three "wait and check" calls in any 120-second window**. The fourth is rejected:

```text
REJECTED: Polling loop detected — 3 poll-type bash calls in the last 120s. Do NOT retry
this call; it will be rejected again.
```

A call counts as poll-mode only when the *whole* script merely waits and reads state — a `sleep` plus `tmux capture-pane`, a `sleep` plus `cat`/`tail`/`head`/`grep` of a marker or log, a bare `capture-pane`, or a bare read of a marker or log. Every command must be on a small read-only allowlist, and shell writes, command substitution and backticks disqualify it outright. So **build, test, git, package-manager and file-editing commands are never classified as polling**, even when they contain a `sleep`. Any non-poll bash call from the same session clears its count.

:::tip[The recommended pattern]
Start the job in `bash`, then attach `monitor` and answer the user. You do not need to sit in a loop — the monitor notifies you exactly once.
:::

When `monitor` is not assigned to the agent, both hints say so and suggest a single short wait plus one capture call instead of a block.

### Safety

The `runpy`, `bash`, `read_file`, and `write_file` tools are protected by a **multi-layer HMADS (Heuristic Mal-Activity Detection System)** that uses a scoring-based approach:

1. **Pattern Matching** — scans commands against categorized regex patterns (destructive commands, sensitive files, SQLite access, etc.), each with a weight score
2. **AST Analysis** (Python only) — parses code into an Abstract Syntax Tree to detect dangerous calls like `exec()`, `os.system()`, `socket.socket()`
3. **Scoring & Decision** — combines all scores with contextual modifiers, then classifies as `safe`, `warning`, `requires_approval`, or `dangerous`

Additionally, `read_file` and `write_file` have a **dedicated SQLite path checker** that detects database file access and requires approval.

See [HMADS](/security/heuristic-code-safety) for full details.

## Usage

### Runpy

```python
runpy(code="print('Hello, World!')")
```

### Bash

```bash
bash(command="ls -la")
```

## Output

Both tools return structured output with:
- `stdout`: Standard output
- `stderr`: Standard error (if any)
- `exit_code`: Return code
- `error`: Error message (if the command was blocked)

## Background Jobs and Monitors

*Introduced in v1.2.0. Jobs now persist across a restart in v1.8.0.*

A background process is never watched by default. Spawning one is silent, so an unrelated `nohup` finishing cannot derail the conversation. The job is still visible: the `/jobs` command and the Session State panel list it, and the `bash` result carries a `job_id`.

When the outcome matters, the agent attaches a monitor:

```python
monitor(
    action="attach",
    target={"job_id": "job42"},
    when={"on_exit": True},
    note="build of the release branch",
)
```

| Condition | Fires when |
|---|---|
| `on_exit` | The process ends, whatever the exit code |
| `on_failure` | The process ends non-zero |
| `log_match` | A regex matches the log |
| `shell` | A shell predicate exits 0 |

Monitors are one-shot: they notify once, then remove themselves. They are persisted as scheduler jobs, capped at 10 per session, and default to a 6-hour expiry.

*Changed in v1.9.0:* a monitor notification is rendered as a **system message**, not as a user bubble, and a monitor-triggered turn **skips the skill reviewer** — no LLM call, no skill write, no note and no cooldown is consumed. A background wake-up also asks the agent to continue unfinished work with its tools, instead of writing a proactive report.

**Since v1.8.0 the job registry is also persisted.** A detached job keeps running through a server restart, its `job_id` still resolves, and an attached monitor keeps watching the live process on both the local and SSH backends. See [/detach and monitors](/agents/slash-commands#job-visibility--monitors).

:::tip[`monitor` travels with `bash`]
`monitor` is now assigned wherever `bash` is, so an agent that can start a background job can always ask to be told when it finishes.
:::

## Additional Built-in Tools

### `abandon_goal`

*Introduced in v1.9.0.*

Lets an agent stop working a [`/goal`](/agents/slash-commands#goal) it has proven impossible — instead of looping until it runs out of nudges.

**Parameters:**

| Parameter | Required | Description |
|---|---|---|
| `reason` | Yes | Why the goal cannot be achieved |
| `attempts` | Yes | What was tried, and how each attempt failed |

```json
{
  "reason": "The file does not exist and no other copy can be found.",
  "attempts": "read_file and find both reported no such file anywhere on the workplace."
}
```

**The claim is verified, not trusted.** Evonic asks the `agent.goal_abandonment` decision profile whether the evidence justifies giving up; when no decision model is available it falls back to the goal evaluator LLM. Two outcomes:

| Verdict | What happens |
|---|---|
| **Accepted** | The goal is cleared, the nudging stops, and the agent is told to explain what was tried and what would make the goal possible. |
| **Rejected** | The goal **stays**. The agent is told why the claim was not enough and must keep working. |

That check is the point: a model cannot silently drop an inconvenient goal. Repeating false claims is bounded by the same nudge budget that limits the goal itself, so an agent cannot abandon-by-spam either.

**What you see as the user:** if the claim is accepted, the agent's next message explains why it stopped, what it tried, and what would unblock it. If it is rejected, the work simply continues — no goal silently disappears.

There is no active goal to abandon outside a `/goal`, and calling the tool then returns `There is no active goal to abandon.`

### `ask_user_question`

*Built in since v1.6.0 — previously a plugin.*

Lets an agent pause mid-turn and ask you up to four multiple-choice questions. Each question can offer 2–4 options, and you can always answer in your own words through **Other**.

```python
ask_user_question(
    questions=[{
        "question": "Which database should I use?",
        "header": "Database",
        "multiSelect": False,
        "options": [
            {"label": "SQLite", "description": "Zero setup, single file"},
            {"label": "PostgreSQL", "description": "Shared, production-grade"},
        ],
    }]
)
```

**Where the answers come from:**

| Channel | How you answer |
|---|---|
| **Web chat** | A question card appears above the chat input — click an option, tick several and press **Done** for multi-select, or type your own answer |
| **Telegram** | Each question arrives as a message with inline-keyboard buttons: tap an option, tick several and tap **Done**, tap **Cancel**, or type a message to answer in your own words |

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `questions` | array | 1–4 questions. Each has `question`, `header` (max 12 chars), `multiSelect`, and 2–4 `options` with `label` and optional `description` |

**Configuration:** every agent has an **Ask User Questions** toggle under *Tools & capabilities*, on by default. You do **not** assign this tool by hand — it follows the toggle, and unchecking it removes the tool from the agent.

:::note
Turning the toggle off closes any question that is still open. The old `ask_user` plugin's tool assignments and enable setting are removed on upgrade, and a leftover `plugins/ask_user/` folder is ignored.
:::

Question status comes back as one of `answered`, `dismissed` (the user closed the card), or `cancelled`. If it returns `unavailable`, the channel cannot ask questions — the agent should just ask in plain text.

*Changed in v1.9.0:* `ask_user_question` is **hidden while autopilot is running**, so an unattended task cannot stall on a question card nobody will answer. If the suppressor itself crashes, the tool still fails closed rather than open.

#### Limiting a tool to specific channels

A tool definition can declare `"channels": ["web", "telegram"]` to be listed **only** on those channel types (`"web"` means the web chat). This is how Evonic keeps a tool that needs rich UI from appearing where it cannot work.

```json
{
  "id": "my_rich_tool",
  "channels": ["web", "telegram"],
  "function": { "name": "my_rich_tool", "description": "..." }
}
```

### `web_fetch`

*Introduced in v1.7.0.*

Read a public web page and return its **readable plain text** with the page title. This is the lightweight option: no browser, no JavaScript, no session. It is the right tool whenever a user hands you a URL or asks for current information from the web.

```python
web_fetch(url="https://evonic.dev/getting-started/overview/")
web_fetch(url="https://example.com/article", max_chars=8000)
```

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `url` | string | required | Absolute `http`/`https` URL to read |
| `max_chars` | integer | `20000` | Maximum characters of extracted text to return, capped at `60000` |

**Returns:** `status`, `url`, `final_url` (after redirects), `http_status`, `content_type`, `title`, `text`, `chars`, and `truncated`.

Private, loopback and internal addresses are refused, so `web_fetch` cannot be used to probe your own network. The tool is defined by `tools/web_fetch.json`, so it behaves like any other built-in tool: assign it to an agent and it appears in the tool list.

:::tip
For pages that need JavaScript, a login, or clicking, use the [Lightpanda browser skill](/skills/lightpanda) instead. `web_fetch` reads static pages and gives up gracefully.
:::

### `recall(mode="paths")`

*Introduced in v1.7.0.*

`recall` has five modes: `fts` (default keyword search), `key` (exact stored key), `think` (synthesis), `graph` (follow relationships) and `links` (KB graph). The new `paths` mode answers a different question: **which directories has this agent actually worked in?**

```python
recall(mode="paths")
recall(query="docs", mode="paths")
```

**Returns:**

```json
{
  "frequent_dirs": [
    {"path": "/workspace/project/src", "hits": 12, "last_used": 1763000000}
  ]
}
```

- Directories are recorded automatically from `read_file`, `write_file`, `str_replace` and `patch` (the file's folder), from `tree` and `stats` (the path), and from `cd` in `bash` scripts.
- It is a database lookup with **no LLM call and no filesystem scan**, so it is far cheaper than searching for a path you already used.
- Temporary and system directories (`/tmp`, `/_self`, `/proc`, `/dev`, `/sys`) are not recorded.
- `query` filters the list by substring; up to 15 directories are returned, most-used first.

:::note[Fixed in v1.9.0]
`recall(mode="paths")` briefly returned an empty list: the listener read an envelope shape that the event stream never sends, so the directory list was never filled. It reads the flat payload again, and up to 15 directories come back.
:::

**Example:** an agent that worked in `/workspace/project/src` yesterday can call `recall(mode="paths", query="project")` instead of guessing where the project lives.

### `mcp_list_servers`

*Introduced in v1.7.0 — part of the MCP Client plugin.*

Lists the MCP servers configured and enabled on this platform with their transport (`stdio` or `http`). It only reads configuration: nothing is started and no server is contacted.

```python
mcp_list_servers()
```

Use it first, then `mcp_list_tools(server)` to see a server's tools and `mcp_call(server, tool, arguments)` to use one. See [MCP Client Integration](/system/mcp/integration).

### Skill tools that return images

*Introduced in v1.7.0.*

A skill tool can return pictures, not just text. The tool adds an `images` key to its result:

```python
{
    "result": "Screenshot captured",
    "images": [
        {"mime": "image/png", "data": "<base64>", "label": "login page"}
    ]
}
```

Evonic then:

1. saves each image as a **session attachment**,
2. replaces it in the tool result with a lightweight reference, and
3. hands the image to a **vision-capable model with vision enabled** on its next call — within the same turn.

If the current model cannot see images, the agent instead receives the stored file path and can pass it to `describe_image`.

Limits: PNG, JPEG and WebP up to 4 MB each, at most four images per result. Anything else is skipped and reported in the result.

### `describe_video`

*Introduced in v1.8.0.*

`describe_video` lets an agent watch a video. It samples frames evenly across the duration, packs them four at a time into 2×2 grids with each cell labelled by its timestamp, and asks a vision model what is happening.

```python
describe_video(path="/workspace/uploads/demo.mp4")
```

```python
describe_video(
    path="/workspace/uploads/onboarding.webm",
    query="Which step does the user get stuck on?",
)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | string | Path to the video file (required) |
| `query` | string | Optional question about the video |

**What it does:**

- Accepts `.mp4`, `.m4v`, `.mov`, `.webm`, `.mkv`, `.3gp` and `.avi` up to **100 MB**.
- Uses `ffmpeg`/`ffprobe` to read the duration and extract frames, with timestamps placed in the slot centres so black intros and outros are skipped.
- Builds 1 to 4 grids depending on length: up to 15 seconds gets one grid, up to a minute gets two, up to three minutes gets three, and longer videos get four.
- Sends the grids through **the same vision-model chain as `describe_image`** — the agent's own vision model first, then the global vision chain.

**When an agent gets it:** the tool is auto-assigned when the agent's **Vision enabled** setting is on, and a video attachment adds a hint naming the tool. Video analysis is visual only — the audio track is not transcribed; use [`transcribe_audio`](#transcribe-audio) for that.

:::note
Video needs `ffmpeg` and `ffprobe` installed on the host running Evonic. If either is missing, the tool says so instead of failing silently.
:::

### `save_artifact`

*Introduced in v0.5.0.*

Save a file to the agent's persistent artifacts directory. Use this to store reports, summaries, generated files, or any output you want to keep beyond the current session.

```python
save_artifact(filename="report.md", content="# Analysis Report...", mime_type="text/markdown", mode="text")
```

See the [Artifacts](/agents/artifacts) page for full details on saving, accessing, and managing artifacts.

### `list_artifacts`

*Introduced in v0.7.0.*

Browse the agent's artifact directory. Returns a list of files stored in the agent's artifacts, with metadata like filename, size, and last-modified time. Automatically granted to any agent that has the `save_artifact` tool.

```python
list_artifacts()
```

**Example output:**
```json
{
  "files": [
    {"name": "report.md", "size": 1245, "modified": "2026-06-12T07:00:00Z", "mime_type": "text/markdown"}
  ]
}
```

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | None | Optional search/filter string to match filenames |

### `forget_memory`

*Introduced in v0.5.0.*

Soft-delete a long-term memory by its ID. Use this when a stored memory is stale, incorrect, or no longer relevant.

```python
forget_memory(memory_id=42)
```

The memory is marked as expired and will no longer appear in recall results. Only super agents can delete another agent's memories.

### `portal_copy`

*Introduced in v0.5.0.*

Copy files between workspaces, portals, or across different paths using a single tool. This is useful for transferring files between different execution environments without manual staging.

```python
portal_copy(src="/_portal/shared_docs/report.md", dst="/workspace/report.md")
```

The source and destination paths accept any file tool path including `/_self/`, `/_portal/`, and regular workspace paths.

### `resolve_agent_approval`

*Introduced in v0.6.78.*

Approve or reject a pending tool-call approval from another agent. This is used in inter-agent workflows where one agent requests permission from another to execute a tool.

```python
resolve_agent_approval(approval_id="abc-123", decision="approve")
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `approval_id` | string | The approval ID from the notification message |
| `decision` | string | `"approve"` or `"reject"` |

The `approval_id` is included in the notification message when you receive an approval request from another agent.



### Injected System Variables

*Introduced in v0.8.0.*

The `send_agent_message` tool supports injected system variables: pass key-value pairs via `injected_system_vars` that expand `` placeholders in the target's system prompt.


## Additional Built-in Tools (v0.8.0)

---

### Built-in Tools (v1.0.0)

#### `send_channel_message`
Send a targeted text message to a specific external channel session (WhatsApp, Telegram, Discord). 

```python
send_channel_message(target=\"sess_abc123\", message=\"Hello from Evonic!\")
```

#### `list_sessions`
Retrieve a list of active sessions for the current agent across all connected channels.

```python
list_sessions(channel_type=\"whatsapp\", limit=10)
```

#### **Transcribe Audio**
Convert audio files uploaded to the workplace into text. The tool uses high-fidelity speech-to-text models to process `.wav`, `.mp3`, and `.ogg` files.

```python
transcribe_audio(file_path=\"/workspace/voice_note.wav\")
```

---

### `agent_info`

*Introduced in v0.8.0.*

Inspect any other agent's full configuration from within a conversation. Use this for self-diagnostic workflows, checking what tools or skills another agent has, or debugging multi-agent setups.

```python
agent_info(target_agent_id="bookstore_bot")
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `target_agent_id` | string | The agent ID to inspect |

**Returns:** Full configuration including tools, skills, channels, KB, artifacts, and model settings.

---

### `fetch_artifact`

*Introduced in v0.8.0.*

The reverse of `save_artifact`: fetch a file from the host artifacts directory back into the sandbox for inspection or processing. This is useful when an agent needs to analyze or modify a previously saved artifact.

```python
fetch_artifact(filename="report.md", dest_path="/workspace/report.md")
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `filename` | string | The name of the artifact to fetch (no path separators) |
| `dest_path` | string | Optional destination path (defaults to /workspace/<filename>) |

See [Artifacts](/agents/artifacts) for the full artifact system documentation.

---

### `graph_query`

*Introduced in v0.8.0.*

Traverse the knowledge graph by following relationships between entities. Use this when you need to understand connections between people, organizations, and projects stored in the agent's long-term memory.

```python
graph_query(entity="Acme Corp", edge_type="founded", hops=2)
```

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `entity` | string | required | The entity (name, alias, or slug) to start from |
| `edge_type` | string | None | Filter: founded, invested_in, works_at, advises, attended, mentions |
| `hops` | int | 2 | How many relationship hops to traverse |

See [Knowledge Base](/agents/knowledge-base) for details on the KB System v2.

---

### Bash Command Param

*Introduced in v0.8.0.*

The bash tool now supports a `command` parameter for direct command execution alongside the existing `script` parameter:

```bash
bash(command="ls -la")
```

Both `command` (for single commands) and `script` (for multi-line scripts) are valid parameters. You can use whichever fits your use case.

---

## Write-vs-Edit Guard

*Introduced in v0.5.0.*

The `write_file` tool now **refuses to overwrite** an existing file. If the target file already exists, the tool returns an error message guiding the agent to use `str_replace` or `patch` for surgical edits instead. This prevents accidental data loss and encourages precise editing.

The error message dynamically suggests the best edit tool based on the agent's assigned tools.

## Improved `patch` Tool

*Introduced in v0.5.0.*

The `patch` tool now uses **tiered fuzzy matching** with three fallback levels:
1. **Exact match** — fast, precise matching of the provided diff
2. **Indent-tolerant** — matches even if indentation differs slightly
3. **Unescape-tolerant** — handles JSON `\\uXXXX` escapes and smart quotes

This makes the `patch` tool more reliable, especially when the LLM produces diffs with minor formatting inconsistencies.

**Since v1.9.0 the tool is idempotent.** A hunk whose change is already present is reported as applied (`already_applied`) instead of failing. That matters because a retried patch — after a timeout, a re-run turn, or an agent that lost track of whether it had applied the edit — no longer needs manual cleanup:

```json
{
  "success": true,
  "already_applied": true,
  "already_applied_hunks": 1
}
```

If the header counts disagree with the hunk body, they are recomputed with a warning rather than rejected.

## File Tools

*Refined in v1.8.0.*

The everyday file tools gained a few changes that matter when an agent works in a large vault:

- **`Grep` and `Glob` are cheaper** — the path and the workspace are stat'ed in a single backend call instead of two round-trips, so a search costs less on a remote or sandboxed workplace.
- **Organizer results are trimmed** — when the KB organizer runs `Grep`, each matched line is cut to about 200 characters so more matches fit inside its output cap.
- **A truncated `Glob` explains itself** — when the result is cut off, it now says how to narrow the search (a deeper path, a tighter pattern) instead of just stopping.
- **`read_file` reads in a 3000-character window for the organizer** — the KB organizer often runs on a small-context model and reads several docs per turn, so it gets a smaller page from every read. Other agents keep the normal window.
- **A bare slug resolves to a document** — the organizer is shown docs by slug, so `read_file("acme-corp")` opens `acme-corp.md` when the exact path does not exist.
- **`skill:direxplorer:Read` is gone** — the core `read_file` tool replaces it, so there is one fewer skill tool to load and the organizer uses the same read path as every other agent.

## The `/_self/` Virtual Path

All file tools (`read_file`, `write_file`, `str_replace`, `patch`) support a special `/_self/` path prefix that always resolves to the agent's own directory on the Evonic server (`agents/<agent_id>/`), regardless of the agent's workspace location.

This is essential because an agent's workspace can be:
- A local directory outside the project root
- `/workspace` inside a Docker sandbox
- A remote directory on an SSH server or Tunnel Workplace

In all these cases, the agent cannot reach its own configuration files using normal paths. The `/_self/` prefix bridges this gap.

### What's accessible via `/_self/`

| Path | Maps to | Description |
|------|---------|-------------|
| `/_self/SYSTEM.md` | `agents/<id>/SYSTEM.md` | The agent's system prompt |
| `/_self/kb/` | `agents/<id>/kb/` | Knowledge base files |
| `/_self/sessions/` | `agents/<id>/sessions/` | Session data |
| `/_self/artifacts/` | `agents/<id>/artifacts/` | Saved artifacts (via `save_artifact`) |

### Examples

```python
# Read the agent's own system prompt
read_file(file_path="/_self/SYSTEM.md")

# Save a new KB file
write_file(file_path="/_self/kb/notes.md", content="...")

# Edit the system prompt
str_replace(file_path="/_self/SYSTEM.md", old_str="...", new_str="...")
```

### Security

- `/_self/` always resolves on the **Evonic host**, even when the agent runs in a sandbox or remote workplace
- Path traversal is blocked: `/_self/../../etc/passwd` is rejected
- Symlink attacks are prevented: the resolved path must stay within `agents/<agent_id>/`
- The resolution happens **before** sandbox/workspace routing, so it works identically in all execution environments

## Best Practices

- Always handle errors gracefully
- Use timeouts for long-running commands
- Avoid running untrusted code
- Keep commands focused and specific

