---
title: Changelog
description: Release history and updates for Evonic.
---

# Changelog

## v1.9.0 — 2026-12-11

*Google Antigravity joins as a chat and image provider, plugins reload without a restart, video generation queues instead of refusing your request — and the "focus" feature is gone.*

:::tip[Three things you will notice first]
- **A new provider: Google Antigravity.** Use a signed-in `agy` CLI as a chat model and an image generator, with no API key. See [Google Antigravity](/proprietary-models/google-antigravity).
- **"Focus" is gone.** Agents accept messages from every session while they work, so there is nothing to clear and no `/unfocus` command. See [Focus mode removed](#focus-mode-removed).
- **`/model` and `/status` tell the truth.** Both now report the model that is actually running — including a per-session override — instead of the agent-level default.
:::

### New Features

#### Google Antigravity (chat and images)

- **A new API format, `agy_cli`** — pick **Antigravity (agy CLI)** as a provider and Evonic spawns `agy -p` for each turn, like the Claude Code CLI provider. No API key: it uses the Google account that `agy` is already signed in with.
- **Sign in once, and Evonic stays out of it** — run `agy` in a terminal and complete the sign-in. Evonic never reads, copies, or refreshes the Google login. A provider that is not signed in returns an error telling you to run `agy`.
- **Evonic keeps control** — the CLI's own shell and write tools are denied, so tool use is emulated through `--json-schema` and every action still passes through Evonic's agent loop, workplaces and safety checks.
- **Pictures, carefully** — attached images are shown to `agy` through its file viewer, confined to the picture folder by a `PreToolUse` hook. If the reply read anything else, it is discarded.
- **Image generation too** — the `image-generator` skill can use Antigravity with no API key. It is off by default, and only `Prompt`, `ImageName` and `AspectRatio` are allowed.
- See [Google Antigravity](/proprietary-models/google-antigravity).

#### Plugins reload without a restart

- **`evonic plugin reload <plugin-id>`** — unloads and loads one plugin inside the *running* server. The CLI calls the server first (a reload inside the short-lived CLI process would leave the server's module untouched) and falls back to an in-process reload when no server is running.
- **Stale plugins are visible** — every 60 seconds Evonic compares each handler's file time with the one it recorded at load, and logs one warning per edit until you reload.
- See [Plugins: Reloading a plugin](/system/plugins#reloading-a-plugin-without-a-restart) and [CLI: `plugin reload`](/cli/plugins#evonic-plugin-reload-plugin_id).

#### Video generation waits its turn

- **Over-limit requests queue, they do not fail** — a request above your per-minute or concurrency cap waits, first come first served, for up to `queue_wait_seconds` (3600 by default, up to 86400).
- **Big requests are produced in batches** — asking for more videos than one provider call allows is split into batches, one after another. If a later batch fails, the videos already made are kept with a warning.
- **Only impossible requests are refused** — a request bigger than the whole quota is rejected immediately with a clear error.
- See [Video Generator](/skills/video-generator).

#### Learned skills now expire

- **Usage is tracked** — loading a learned skill with `use_skill`, or running one of its tools, records `usage_count` and `last_used_at`.
- **Six months of silence is enough** — a skill whose last use and last write are both older than 183 days is removed **when a new learned skill is created**. There is no scheduler, and the new skill is always kept.
- See [Skills: Learned skills](/skills/skills#learned-skills).

#### Abandon an impossible goal

- **`abandon_goal`** — an agent working a `/goal` can now declare the goal impossible, with a reason and the attempts it made.
- **The claim is checked** — the `agent.goal_abandonment` decision profile verifies it (falling back to the goal evaluator when no decision model is available). A rejected claim keeps the goal and tells the agent to keep working.
- See [`abandon_goal`](/agents/tools#abandon_goal).

#### Stop a process, detach a monitor

- **A Danger-zone Stop process button** on the agent detail page ends a background job, and any monitor watching it is detached automatically.
- **A per-monitor Detach button** stops the *watching* only — the process keeps running.
- Both ask whether to notify the agent, stay silent, or cancel.
- See [Session State controls](/agents/agent-state#stopping-a-process-or-detaching-a-monitor).

#### Safety: parallel voting and an SSH guard

- **HMADS, DMSS and the new SSH guard now run in parallel and vote** — a hesitant model can no longer wave through a command that HMADS flags. A confident DMSS answer still wins, but an unconfident one now counts as a vote and the stricter verdict applies.
- **`safety.ssh_guard`** measures `reads_ssh` and `overwrite_ssh`. Merely naming `~/.ssh/id_rsa` is no longer treated as reading it, and a confident "nothing in `~/.ssh` is touched" removes HMADS's SSH matches from the vote.
- See [DMSS: How a command is decided](/security/dmss#how-a-command-is-decided).

#### Smarter task routing

- **`cmp.path_route`** — a fast decision model classifies each message as continuing the current task, returning to an earlier one, or starting a new one. When it is off or unsure, the original LLM detector decides.
- **`agent.task_relevance`** — a clearly unrelated message can clear a stale task list. It is off until you pick a model, and it never clears a plan-mode list or a list under an active `/goal`.
- **Each CMP path keeps its own task list** — a new branch starts empty, and returning to a path restores that path's list.
- See [CMP: Routing a turn](/system/memory/cmp#routing-a-turn-with-a-decision-model).

#### Model chains per agent

- **Agent settings now use the same chain card as System settings** — one main model plus up to five ordered fallbacks, instead of a model and a single fallback.
- **The chain is stored in `agents.fallback_model_ids`**, with the first entry mirrored into `fallback_model_id` so older readers keep working.
- See [Models: Per-agent chains](/system/models#per-agent-chains).

#### Kanban follows your session

- **Workflow state is per session** — a task picked in one session no longer leaks reminders, autopilot nudges or its plan file into every other session of the same agent.
- **Comments are throttled per task** — at most 100 per 10 minutes (shared by every author) and 300 in total.
- **The task notification states whether autopilot is on.**
- **Every agent ships with the task-creation rules** (`kanban-task-creation-procedure.md`), which keep tasks atomic.
- See [Kanban: Limits and session scope](/skills/kanban#limits-and-session-scope).

### Improvements

- **`bash` rejects polling, not just long sleeps.** Any script whose worst-case inline wait is above 10 seconds is rejected — a single long `sleep`, a `sleep` inside a loop (iterations × sleep, nested loops multiply), or several short sleeps that add up. A session may also make at most three "wait and check" calls in any 120-second window. Both rejections point at `monitor`. See [`bash` polling guard](/agents/tools#polling-guard).
- **Monitor notifications look like system messages** — they render in the system style instead of as a user bubble, and a monitor-triggered turn skips the skill reviewer, so no LLM call or skill write happens.
- **A setting above its cap is clamped.** An oversized `max_concurrent_requests`, `requests_per_minute`, `videos_per_day`, `queue_wait_seconds` or output-size value used to make *every* video request fail; now it is held to the cap. A value that is not a positive integer is still reported by name.
- **HMADS has a command tester** — paste a command and see the HMADS verdict without running anything. The evaluation dashboard now names the model it ran by display name.
- **OpenCode decision models just work** — OpenCode catalog entries route through the SystemOne protocol without extra configuration.
- **`ask_user` is hidden during autopilot**, so an unattended run cannot stall on a question card nobody will answer.
- **A CLI-backed model no longer ends a turn claiming a tool does not exist.** A reply written on the wrong channel (native markup, or "no such tool available") is detected, corrected and retried once, and leftover fake call markup is stripped from the visible answer.
- **An over-long chain of thought is never published as the answer.** Reasoning is only promoted to the final answer when the turn finished normally and the deliberation is under 4,000 characters; otherwise a short, clear error is shown.
- **Interceptors can no longer reject the final answer forever** — a turn allows three pre-final injections in total and two per interceptor, then delivers the model's answer as-is.
- **`patch` is idempotent** — re-applying a hunk that is already in the file reports success (`already_applied`) instead of failing, so a retried edit no longer needs manual cleanup.
- **Wiki-link previews work in sub-agent rooms**, and the Decision Models Playground honours the global default models.
- **WhatsApp reconnects with the current client revision**, and Text to Speech accepts any voice ID while its allowed list is empty.

### Bug Fixes

- **`/model` and `/status` report the model that actually runs.** Both showed the agent-level default and ignored a per-session override, disagreeing with the chat and the Agent State panel. `/model` now labels the effective model "(session override)" and adds the agent default when it differs; `/status` uses it for the Model line and the Codex Fast check.
- **`recall(mode="paths")` returns recorded directories again.** The listener read an envelope shape the event stream never sent, so `frequent_dirs` stayed empty.
- **Stuck background jobs stop showing "running" forever.** Three unanswered probes over at least 30 seconds turn a job into `unknown`, and the tmux and screen probes match session names exactly.
- **One click can no longer hand an agent several tasks at once.** A batch assignment notifies each agent at most once.
- **Bulk task creation imports its sibling tool correctly** instead of raising "attempted relative import with no known parent package".
- **`ask_user` fails closed when its suppressor crashes**, so autopilot can never stall on a question.
- **Slash commands are no longer marked "Queued"**, and a new task starts from a genuinely cleared context even when the previous turn was still running.
- **The kanban progress reminder no longer re-arms itself** after a comment, so a comment-only turn produces no reminder.
- **The DONE reminder fires only on a real completion** — "waiting to mark done", "not done yet" and similar phrasing no longer count.
- **Saving WhatsApp images and voice notes no longer drops the message**, and WhatsApp media downloads are reported when they fail.

#### Focus mode removed

The whole focus subsystem is gone: the `focus` and `focus_reason` fields, the cross-session focus guard, the "busy" rejection, the free-notification path, the `/unfocus` command, the plugin busy-message API and the UI badge.

**What this means for you:** an agent accepts messages from every session while it works, and you no longer need to clear anything before talking to it from another chat. The old focus fields were also behind a broken Session State request (`HTTP 500`), which this release fixes as a side effect.

## v1.8.0 — 2026-11-27

*The chat room moves into your terminal, chat and decision models get real fallback chains, evaluation switches to absolute points — and the installer finally explains what it is doing.*

:::caution[A command was renamed]
`evonic terminal` is now `evonic chat`. The old name is gone, not aliased, so any script, alias or habit that still calls `evonic terminal` breaks until it uses `evonic chat`.
:::

### A Chat Room in the Terminal

- **`evonic chat <agent-id>`** — talk to an agent without opening a browser, with Markdown rendering, streamed replies and one-line tool calls. See [Terminal Chat Room](/cli/chat).
- **It is a thin client of the running server** — the same web chat endpoints plus the realtime SSE stream, authenticated with a local Bearer token derived from `SECRET_KEY` and accepted only on the chat, session, approve, stream and stop routes. No separate login, no second database.
- **Turns started elsewhere show up** — messages and replies from another client, a channel or another agent render while your prompt is idle. A reply that was already streamed is not printed twice.
- **Approvals work in the room** — the panel asks `Approve? [y/N]`, and a turn started elsewhere can be resolved with `/approve` or `/reject`.
- **The header names the model** — the agent's model display name (or the global default) is visible while you chat, and `ask_user_question` returns `unavailable` in `cli_` sessions instead of blocking a turn that nothing can answer.

### Main-Plus-Fallback Model Chains

- **One ordered table per chain** — the default model plus up to five fallbacks, and a separate chain for vision models. The runtime walks the chain in order for agents on the global default, `LLMClient` default callers, the Kanban enhancer and `describe_image`.
- **Stored as a JSON list** — the older single-model settings mirror the first entries, so an installation that predates the chain reads as a one-model (or two-model) chain without migration.
- **A shared picker** — search, order, remove and drag models in one modal; a pill can be removed in place and saves immediately. The Explorer skill gained `model_chain` and `model_list` variable types for its own settings.
- See [Models: Model Chains](/system/models#main-plus-fallback-model-chains).

### Fallback Chains for Decision Models

- **Up to five ordered fallbacks** — stored in `fallback_model_ids_json` and mirrored to `fallback_model_id`, so older rows and callers keep working.
- **The attempt cap adapts** — a longer chain may raise the number of attempts so each model gets one try, while the profile's `retry_limit` still bounds the total.
- **Profiles with no model of their own** run on a global default decision chain, edited above **Task Classifier** in **System › General › Models & Routing**.
- **Programmatic overrides** — `ask()` and `notify_agent()` accept `override_fallback_model_ids`, stored with the override as `model_override_fallback_ids` and tried first by the LLM loop. The KB organizer row uses `kb_organizer_fallback_model_ids`.
- See [Native Decision Model: Fallback Chains](/system/decision-models#fallback-chains).

### Model Configuration Export and Import

- **Move models between installations without retyping them** — `GET /api/models/export` downloads all models (or the `?id=` ones) with the providers they use, and `POST /api/models/import` creates them on another instance.
- **Credentials never travel** — no API keys, OAuth tokens or provider connection options, and endpoints carrying userinfo or a query string are dropped. `is_default` is always `false`.
- **The import is careful** — each model is validated as if it were created by hand, `dry_run` reports the plan first, existing models are skipped, existing providers are reused untouched, missing providers are created without credentials, the default model is never picked, and invalid entries are reported while the rest import.
- **Two new buttons** — **Config from file** in the Add Model modal and **Export** in the Edit Model modal.
- See [Models: Export and Import](/system/models#export-and-import-model-configuration) and the [Models API](/reference/api-models).

### Evaluation in Absolute Points

- **Points instead of a 0–1 average** — a test earns `score × level × weight` points and a run's total is the plain sum over the tests it ran (`evaluator/points.py`), stored with its test count. Adding a test no longer changes a finished run's total.
- **Every result keeps its own arithmetic** — weight, max and earned points, evaluator id and a definition hash, and each run records a test-set fingerprint.
- **The leaderboard compares like with like** — it ranks best points within one test set rather than `MAX(overall_score)` across mismatched sets.
- **New `/history/compare` page** — two runs side by side on the tests they share, separating tests that changed, tests only one run has, and tests whose pass/fail flipped.
- See [Evaluation: Scoring in Points](/evaluation/evaluation-workflow#6-scoring-in-points).

### One Score That Always Fits Two Digits

- **The displayed score is derived** — `100 × (1 - e^(-points/150))`, shown as 0–99.9. It depends only on the run's own points, so adding tests later never moves an old score, and more points never give a lower score.
- **Both numbers are always available** — the raw sum stays as `total_points`, and the folded score is added to the summary, matrix and status APIs; leaderboard rows gain `best_score`.
- Where to see them: the run card, completion modal, history list and detail, compare page, leaderboard, dashboard alert and written summary all show the folded score, while the run detail still shows the point total.

### Agentic KB Organizer Evals

- **Eleven new L3–L5 `kb_org_*` tests** run the production tidy pass for real: the live planner prompt, real `Read`, `Grep`, `Glob`, `str_replace`, `write_file` and `delete_file` against a temporary vault, under the production per-step cap.
- **The engine records why the loop stopped** — `final`, `max_turns`, `llm_error` or `duplicate_loop` — and keeps every tool path inside the vault.
- **Scoring covers what matters** — real fixes, no-harm traps, edit discipline and an honest summary, with caps for corrupted or rewritten docs.
- See [Evaluation: Agentic KB Organizer Evals](/evaluation/evaluation-workflow#agentic-kb-organizer-evals).

### A Quieter, Safer Installer

- **Never deletes your directory** — an existing non-git `EVONIC_HOME` is moved to a timestamped `.bak` directory instead of being removed, and clone, checkout and `pip` run quietly with the log shown only on failure.
- **Finishes the job** — after installing it offers a terminal wizard or finishing in the browser, then offers to start Evonic and prints the URL. A failed setup no longer aborts the installer; it tells you how to retry.
- **Unattended mode** — `EVONIC_YES=1` answers every prompt, runs `evonic setup --non-interactive` and starts the platform.
- **It can install what is missing** — git, Python 3.9+ or the venv module through `brew`, `apt-get`, `dnf`/`yum`, `pacman`, `zypper` or `apk`, after showing you the exact command.
- **Branch and fork installs** — `EVONIC_REF` installs a tag or branch instead of the latest release, and `EVONIC_REPO` clones another URL or path.
- See [Installation](/getting-started/installation).

### A Fresh Install Always Has a Password

- **`evonic setup` asks for it** — and re-prompts on a bad password instead of skipping it. Leaving it empty, or using `--non-interactive`, generates a random password, prints it and saves it to `data/initial_admin_password` (mode `0600`).
- **`evonic start` and `app.py` do the same** for an installed instance that has no password, so a dashboard can never be left with no way in.
- **`evonic pass` applies immediately** — a running server re-reads the hash at sign-in, so no restart is needed. The login page guide and a first-sign-in note say where the generated password is.
- See [Setup Wizard: Step 4](/getting-started/setup-wizard#step-4-password).

### A CLI Banner That Knows the State

- **The bare `evonic` command and a foreground `evonic start`** now open with the mascot and wordmark in a colour-of-the-day gradient, followed by a card with the version, whether the server is running and at which URL, and one real command as the tip of the day.
- **It stays readable everywhere** — the mascot appears at 90+ columns, the wordmark alone when narrower, and everything is plain when the output is piped.

### Improvements

- **`describe_video`** — a new vision tool samples frames across a video into labelled 2×2 grids and describes them with the same vision chain as `describe_image`. It is auto-assigned when Vision is on and hinted when a video is attached. See [Tools: describe_video](/agents/tools#describe_video).
- **Background jobs survive a restart** — the job registry is persisted in the database, so a detached job keeps running and an attached monitor keeps watching it on both the local and SSH backends. See [Background Jobs and Monitors](/agents/tools#background-jobs-and-monitors).
- **A shared model picker for plugins** — `evModelPicker.open()` (`js/ev-model-picker.js`) is loaded on every page with the AI logos, and `GET /api/models/choices` returns the enabled chat models with what the picker shows. See [Plugin SDK: Model Picker](/plugins/sdk#model-picker).
- **One-shot agent sessions can be resumed** — `ask()` takes an optional `key`; calls with the same sender and key share `__agent__oneshot__<sender>_<key>` instead of a new random session each time. From a one-shot session, `send_agent_message` waits for the reply in the same call and never forwards it, and identical calls from the same sender within 60 seconds are refused. See [Agent Messaging: One-Shot Sessions](/agents/agent-messaging#one-shot-sessions).
- **`bash` refuses a `sleep` longer than ten seconds** and points at `monitor` instead, so a blocking wait cannot park a turn.
- **WhatsApp media reaches the agent** — a download requests a media re-upload, audio and video are delivered, and a failed image, audio or video download is reported instead of silently dropped. A saved voice note or image also keeps its `original_filename`, so the attachment marker no longer drops the message. See [Channels: WhatsApp media](/agents/channels#whatsapp-media).
- **The KB organizer audits a ledger-driven batch** — new docs, then changed ones, then the longest-unaudited docs plus their linked neighbours, with heuristic findings pre-computed in code. The agent is kept on the listed focus docs, vault-wide searches are forbidden, `privnt/` is not scanned, a manual run's sessions are kept for 7 days, and it is capped to two tool calls per step with a smaller Read window. See [Knowledge Base: The KB Organizer](/agents/knowledge-base#the-kb-organizer).
- **Tool-calling evals share one workspace** — `write_file`, `read_file`, `bash`, `runpy` and `str_replace` mocks see the same files, so a written file can be read back and chained bash works. Runs stop at 50 turns, and a run still calling tools at the cap has its score halved, is marked failed and records `max_turns_exceeded`.
- **`Grep` and `Glob` are cheaper and clearer** — the path and workspace are stat'ed in one backend call, an organizer's matched lines are trimmed to about 200 characters, and a truncated `Glob` says how to narrow the search.
- **`read_file` window for the organizer** — the KB organizer reads in a 3000-character window and can open a doc by its bare slug; `skill:direxplorer:Read` is gone in favour of the core `read_file` tool.
- **The LLM client recovers from a stalled generation** — it caps runaway reasoning and retries a `generation_timeout` with half the output budget and thinking turned off.
- **Plugin exports are named and leaner** — the zip is `<id>-<version>.zip` and `.log` files are skipped, on top of the `.git` and `node_modules` skip.
- **Agents grid is easier to scan** — each card is two columns with a 1:1 cropped avatar (7rem wide, 5rem under 420px) that requests the `large` avatar variant, the create-from-template modal gained a workplace picker, and generated avatars can be full squares with `?shape=square`.
- **The chat timeline explains model switches** — a fallback entry names the model now in use, and a failed `!command` offers an **ask agent to check** link that quotes the command into the composer.
- **Questions are easier to find** — the chat scrolls back to an open question card when you return to the tab, and again once history has rendered.

### Behaviour Changes

- **`evonic terminal` → `evonic chat`** — the command was renamed and the old spelling removed.
- **Evaluation numbers changed meaning** — the headline score is now the folded 0–99.9 value derived from absolute points, not a weighted 0–1 average. Compare runs on the `/history/compare` page, which only measures the tests two runs share.
- **A fresh installation always has an admin password** — if you did not type one, it was generated. Read it from the installer card or `data/initial_admin_password`, then change it with `evonic pass`.
- **`evonic pass` no longer needs a restart** — the new password applies at the next sign-in of the running server.
- **`ask_user_question` is unavailable in the terminal chat** — the agent is told to ask in plain text instead of waiting for a card that cannot be drawn.
- **An agent on the global default now walks the whole default chain** — a failing main model falls through every configured fallback, not just one.
- **Plugin export filenames changed** — a script that downloaded `<plugin_id>.zip` must expect `<plugin_id>-<version>.zip` when the manifest carries a version.

### Bug Fixes

- **An agent session used as a reply origin is a complete route again** — an `__agent__` origin no longer needs a separate `origin_session_id`, so a plugin verification answer is no longer delivered into a live human chat where memory writes are allowed. Human origins still require an explicit session id, and a forward into a vanished agent session is marked not-to-be-remembered.
- **`monitor` is assigned wherever `bash` is** — the rule now lives in `tool_assignment.apply_implicit_tools` and is used by `build_tools()`, `runtime.py` and `prefetch.py`, so the tool is no longer listed and then rejected on every call. Bash hints mention `monitor` only when it is available.
- **Intermediate responses are hidden again** — and the last one is revealed when `ask_user` stops the turn, so a model that writes a note before every tool call no longer buries the conversation. The text still lands in the timeline.
- **`/dump` finds sub-agent sessions** — the session log is resolved through `ChatLog`, so a session kept under `/tmp` is found instead of reported missing.
- **Dark-theme contrast** — user bubbles are darkened and send, scroll-to-bottom and filled buttons in Gruvbox Dark take a dark foreground, with plugin tab styles re-tinted through `EvTheme.retint`.

## v1.7.0 — 2026-11-17

*A browser your agents can drive, a knowledge graph that actually scales, MCP servers over plain HTTP, and per-model reasoning effort — plus a Podman sandbox and self-registering Evonet nodes.*

### Lightpanda Browser Skill

- **A headless browser as nine lazy tools** — `lightpanda_fetch`, `lightpanda_read`, `lightpanda_act`, `lightpanda_extract`, `lightpanda_screenshot`, `lightpanda_run`, `lightpanda_mcp`, `lightpanda_status` and `lightpanda_stop`. Agents can read pages as Markdown, click and fill forms, pull fields with CSS selectors, screenshot, and replay deterministic scripts. Lightpanda is a fraction of Chromium's memory and runs without Docker, a browser image or an API key.
- **The skill installs its own binary** — requirement checks accept skill-local `search_paths`, so `skills/lightpanda/bin/lightpanda` resolves without being on `PATH`. `evonic doctor --fix` repairs a missing binary, and `doctor` now reports skill checks next to plugin checks (`backend/skill_doctor.py`).
- **Cookies from a `cookies.txt` dump** — one textarea in the Lightpanda skill settings takes a Netscape cookie export as-is and materialises it as a `0600` jar. Lightpanda filters the jar per host, so sites never share a session. `lightpanda_cookies` manages status, set (with merge), delete, clear and verify, and **never echoes a cookie value back**. The earlier per-site profile editor is gone.
- **Safety defaults** — only `http`/`https` URLs are accepted, private networks are blocked by default (SSRF guard), robots.txt is honoured on request, and telemetry is disabled for every child process. See [Lightpanda Browser](/skills/lightpanda).

### 3D Knowledge Graph

- **WebGL instead of SVG** — the agent knowledge graph is drawn with three.js, so it stays responsive with tens of thousands of nodes. The force layout runs in a Web Worker and nodes and edges are single draw calls.
- **Orbit, click, fly** — the graph orbits slowly by default. Clicking a node (or a search result) stops the orbit, flies the camera to it and opens a balloon with its title and description; clicking the balloon opens the editor.
- **Level of detail** — lightly referenced nodes hide as you zoom out while heavily referenced ones are drawn larger, so a big vault stays readable.
- See [Knowledge Base: the 3D graph](/agents/knowledge-base#the-3d-knowledge-graph).

### MCP over Streamable HTTP

- **Remote MCP servers without a subprocess** — an `MCP_SERVERS` entry can be `{"url": "...", "headers": {...}}` instead of `{"command": ...}`. Messages are POSTed with the configured headers, the `Mcp-Session-Id` from `initialize` is reused and re-established once when it expires, and replies may be JSON or an SSE stream with pings answered.
- **Works behind Cloudflare** — a browser User-Agent is sent on HTTP transports, so a Cloudflare-fronted server no longer answers `1010`.
- **New `mcp_list_servers` tool** — an agent can see which servers are configured and on which transport before listing tools. The stdio transport is unchanged.
- See [MCP Client Integration](/system/mcp/integration).

### Reasoning Effort

- **Per model and per agent** — models store a `reasoning_effort` value set in the model modal and forward it on every call. An agent can override it without cloning the model — for example one DeepSeek agent at `max` while the rest keep `high`.
- **Precedence is agent → model → absent** — `low`, `medium`, `high` and `max` are the accepted values, matched case-insensitively. An empty string or `null` clears the override, and cloning, export and import carry the setting.
- See [Models: Reasoning Effort](/system/models#reasoning-effort) and [Creating Agents: Reasoning Effort](/agents/creating-agents#reasoning-effort).

### Podman Sandbox Backend

- **`SANDBOX_BACKEND=podman`** — runs agent `bash` and `runpy` in a rootless Podman container using the same image, mounts and labels as the Docker backend, with no Docker daemon required.
- **Rootless details handled** — the image defaults to `localhost/evonic-sandbox:latest` (`SANDBOX_PODMAN_IMAGE` overrides it), `--userns=keep-id` plus `--security-opt label=disable` keep the bind-mounted workspace writable, and `--restart=no` replaces the restart policy rootless Podman rejects while the startup sweep restarts persistent containers.
- **`evonic doctor` checks the runtime the backend selects** — container selection, cleanup and pool guards are runtime-neutral.
- See [Sandbox: Podman](/agents/sandbox#podman-sandbox-v170).

### Evonet Join-Token Registration

- **Self-registration instead of pairing codes** — an admin enables **Evonet Join Token** in **System Settings**, and any Evonet presenting that token gets a workplace created automatically through `/api/connector/join`.
- **Stable device identity** — re-joining from the same device reuses its workplace (the device id is stored in `~/.config/evonet/device_id`). Regenerating the token does not disconnect workplaces that already joined.
- **New client commands** — `evonet join --server <URL> --token <TOKEN>` plus a one-line install script that downloads, verifies, joins and installs a service. Evonet is now 1.3.0.
- See [Evonet: Auto-register with a Join Token](/evonet#auto-register-with-a-join-token).

### Plugin and Skill Updates from a Zip

- **Diff review before applying** — uploading a newer zip shows a per-file diff, a second confirmation dialog, and applies with **automatic rollback** if anything fails.
- **Skill settings survive** — a skill update keeps its saved `config.json`.
- **More forgiving zips** — validation ignores junk paths (`.pytest_cache`, `__pycache__`, `.DS_Store`, `*.bak-*`), plugin template directories are resolved dynamically, and plugin zips may ship compiled handler, routes and tool modules.
- See [Plugins: Update a Plugin](/plugins/setup#update-a-plugin).

### Patch and Diff Files

- **`.patch` and `.diff` are first-class** — they are accepted as chat attachments and render in a highlighted diff viewer (per-file cards, old/new line gutters, word-level change highlighting) in the artifact modal and the **Agent Artifacts** tab.
- **Tool output too** — str-replace and diff-type tool parameters render with the same viewer inside chat bubbles, falling back to plain highlighting when the text has no hunk headers.
- See [Artifacts: Diff Files](/agents/artifacts#patch-and-diff-files).

### Other New Tools

- **`web_fetch`** — reads a public web page and returns its readable plain text with the page title. Private, loopback and internal addresses are refused. See [Tools: web_fetch](/agents/tools#web_fetch).
- **`recall(mode="paths")`** — returns the directories an agent has actually worked in, so it looks a path up instead of searching the filesystem again. No LLM call is involved. See [Tools: recall](/agents/tools#recallmodepaths).
- **Skill tools can return images** — a tool may add `"images": [{mime, data, label}]` to its result; each image becomes a session attachment, and a vision-capable model sees it within the same turn. Otherwise the agent gets a path for `describe_image`.

### Improvements

- **Login without a password is explained, not broken** — the login page now says **Password not configured** and shows the `evonic pass` → reload guide, disabling the form instead of failing every submit. On a fresh install it links to the setup wizard.
- **Channel sends report what happened** — `deliver` and `deliver_as_bot` return `sent`, `queued`, `failed` or `unknown` (a timeout after handover — the message may have arrived, so do not re-send it). `PluginSDK.send_message` no longer reports success when the channel refused the message.
- **Decision models can be tested** — a test button on the decision model card and in the model form; the provider test endpoint accepts an optional `base_url`, so a connection override can be tested before saving. A native SystemOne decision model no longer fails the test.
- **Plugin export is leaner** — exported zips skip `.git` and `node_modules`.
- **Slow answers are not cut off** — the LLM client defaults the HTTP read timeout to 900 seconds when a model sets none.
- **Model pickers show only the model name** — the stale registry id no longer sits next to the name.
- **Setup seeds a capable super agent** — the super agent created by the wizard or `/api/setup` starts with Vision, Audio and Attachments enabled, so it accepts images, voice notes and documents from the first login.
- **Agent Panel reordering** — grip handles in edit mode, `Alt+↑`/`Alt+↓` on a focused button, order saved immediately and synced to open tabs.
- Fixtures, tests and docs no longer carry real brand names, personal names or infrastructure identifiers, and the deprecated `auto_improver` plugin is removed.

### Bug Fixes

- **Autopilot runs no longer receive `ask_user`** — a question can no longer stall an unattended kanban run. Plugins can hide a tool per agent through the new `register_tool_suppressor` hook. Autopilot **OFF** is unchanged.
- **Native image input honours the agent's Vision switch** — not only the model's **Vision Supported** flag. The "Use the `describe_image` tool" hint is no longer emitted for an image that is already attached.
- **Intermediate responses appear in chat again** — a rebuild had dropped the handler and the live text never reached the chat.
- **Disabled agents no longer appear in the `Ctrl+G` quick search.**
- **Login hardening** — an IP's attempt entry is dropped when its window expires, the post-login redirect target rejects backslashes, and the setup page requires a login for test-connection once setup is complete.
- **The plan-file fallback is limited to `plan/`** — an unrelated Markdown file in the workspace is no longer loaded as a plan.
- **Sandbox reporting** — the image is checked before a container starts, a missing image is named instead of reported as an anonymous failure, and `pull access denied` is treated as a missing image rather than an authentication problem.
- **The active fallback model is persisted** for agents on the global default, so a reset no longer leaves the badge and the actual model out of step.
- **Disabled slash commands are enforced at execution time**, not only when the command list is rendered.
- **Malformed `*_JSON` plugin configuration is rejected** instead of silently ignored.
- **`set_owner_name` no longer overwrites a super agent's `SYSTEM.md`.**
- **Large MCP tool listings are no longer truncated** mid-JSON.
- **The connection-test toast no longer leaks the resolved endpoint** — the full probe output stays in the modal.

## v1.6.0 — 2026-10-31

*A built-in Ask User Question tool, model types that split chat LLMs from decision models, a model-first DMSS enforce mode, a dense Kanban table view — and three removals that break existing scripts.*

:::caution[Read this first]
v1.6.0 removes `evonic backup --encrypt`, the Atomic Task Graph (ATG), and the `sshc` tool. If any of your scripts, prompts, or agents rely on them, read [Removed](#removed) before upgrading.
:::

### Ask User Question Is Now Built In

- **No plugin, no assignment** — Ask User Question ships with Evonic instead of living in a plugin. Every agent gets an **Ask User Questions** toggle under *Tools & capabilities*, on by default, and no tool assignment is needed. Turning it off removes `ask_user_question` from the agent and closes any question that is still open.
- **Clean upgrade** — the old plugin's tool assignments and enable setting are removed on upgrade, and a leftover `plugins/ask_user/` folder is ignored.
- **Per-channel tool visibility** — a tool definition can declare `"channels": ["web", "telegram"]` to be listed only on those channel types, so a tool that needs rich UI never appears where it can't work.

### Questions and Approvals on Telegram and in the Browser

- **`ask_user` on Telegram** — each question arrives as a message with inline-keyboard buttons. Tap an option for a single-choice question; for multi-select, tick several and tap **Done**. **Cancel** stops the question, and typing a normal message answers in your own words.
- **Browser notifications** — Evonic can notify you when an agent asks a question or a command needs approval, so background tabs don't hide work that is waiting on you. Enable it with **Notify me in this browser** on the question card or the approval modal.
- **Notification rules** — a question does not notify while you are watching that agent's chat, and an approval does not notify while an Evonic tab is focused. Each event notifies at most once per browser and its notification closes once it is resolved. Browser notifications need HTTPS or localhost, plus at least one open Evonic tab.

### Model Types

- **Type: LLM or Decision** — models now declare a type that replaces the descriptive Remote/Local field and the separate "Decision Models capability" checkbox. Decision models serve Decision Profiles and DMSS only, and they are hidden from the agent and chat model pickers, so you can't accidentally chat with one.
- **Upgrade behaviour** — a model that advertised decision support becomes a decision model. If agents also used that model for chat, it stays an LLM and a decision copy takes over its Decision Profile references. `remote` and `local` values from older rows are read as LLM.
- **Card-to-edit** — clicking a model card in **System › Models** now opens its edit dialog.

### DMSS: Model-First Enforcement

- **Decision models instead of endpoint URLs** — DMSS now picks a decision model from **System › Models** rather than taking a raw provider endpoint URL. The endpoint and credentials come from that model's provider. On upgrade, a configured `decim_safety.provider_endpoint` (or `DECIM_SAFETY_SYSTEMONE_ENDPOINT`) moves into a SystemOne provider and the built-in LiquidAI d1-3B decision model is selected.
- **DMSS decides, HMADS is the fallback** — in enforce mode the DMSS model checks a command first and a confident decision is final. HMADS runs only when the DMSS result is unusable: timeout, provider error, open circuit breaker, malformed answer, or confidence below `minimum_confidence`. Shadow mode is unchanged.
- **HMADS safety floor** — HMADS does not act as a floor on DMSS decisions unless the new `hmads_floor` switch is on. Turn it on where local rules such as `git add -A` must still require approval; the floor can raise the DMSS severity, never lower it.
- **Explicit enforce switches** — *Enforce behaviour* holds two toggles: **Record allowed decisions** (store every allowed check in the activity table — refusals are always stored) and **HMADS safety floor**. The Provider card again shows a `recording` indicator.

### Kanban

- **Table view** — the board now has a dense table view with column filters, pagination, and bulk actions, so a large board can be reviewed and edited in a grid alongside the card view.

### Safety

- **Root scans are auto-rejected** — a command that would scan the whole root filesystem (such as `find /` or `tree /`) is refused outright instead of prompting for approval, so a runaway scan can no longer stall a session on an approval dialog.

### Tools

- **`update_tasks` tool `update` action** — the task tool can now patch specific tasks by ID instead of replacing the whole list. Pass items with `id` plus a new `text` and/or `status`; unlisted tasks are left untouched.

### Improvements

- **Model switcher** — the model search input takes focus whenever the dialog opens, so typing starts filtering immediately.
- **Host `PATH`** — SSH and Evonet `bash` and `runpy` calls resolve the host `PATH`, so commands and interpreters are found the same way as in a normal login shell.
- **DMSS telemetry** — the activity table is simplified, the telemetry API accepts agent, `decided_by`, and verdict filters, and each row records the agent id and per-engine check time.
- **`/goal` ordering** — the `/goal` `[SYSTEM]` event renders before the thinking bubble.
- **Kanban polish** — tidied Add Task modal layout and dropzone, pointer cursors on all board buttons, and the Create Task button aligned to the right.
- **Agents** — attachment notes are kept on messages injected mid-loop, and background job logs are readable on macOS hosts.
- **Evonet** — the desktop GUI records crashes, can no longer leave the server-switch guard stuck, and no longer freezes on macOS during long sessions.
- **Scheduler** — run dates are shown in the browser's local timezone.

### Removed

- **`evonic backup --encrypt`** — removed together with the `cli/backup_crypto.py` module behind it. That module was a hand-written "AES-256-GCM" implementation that did not produce AES at all: the computed S-box collapsed to a single constant value, so files were effectively XOR-masked rather than encrypted, and it was also unusably slow (about 18.6 KB/s). `--encrypt` now fails with an explanatory error that points to file-level encryption with `gpg` or `age`, so existing scripts break loudly instead of silently writing an unencrypted backup. `evonic restore` rejects any archive that is not plain gzip, bzip2, or zip, and **backups created earlier with `--encrypt` can no longer be restored by this tool**. Plain backups are unaffected. See [Backup & Restore](/cli/backup).
- **Atomic Task Graph (ATG)** — the `atg` package, the `compile_task_graph` builtin, the `enable_atg` flag, and CMP's dependence on ATG state are gone. ATG compiled a task into a fixed DAG before any context was gathered, which fits poorly with exploratory coding and ops work, and its benefit was never measured. Persisted session state that still carries an `atg` key deserializes unchanged, and the unused `enable_atg` column is left in place.
- **`sshc` tool** — removed together with its per-session SSH connection backend. Use the [SSH workplace](/agents/workplaces) and the regular `bash` tool instead; see [Moving from `sshc`](#moving-from-sshc).

### Moving from `sshc`

| Before | Now |
|---|---|
| `sshc(host=..., command=...)` set up and ran a single SSH session | Create a **Remote** workplace with stored credentials (`/workplaces`) |
| Connection handled per session by the tool | The workplace auto-connects, and the agent switches to it |
| Commands sent through `sshc` | Run the same commands with `bash` — it executes on the workplace |

### Bug Fixes

- **Safety telemetry** — `decim_safety_events` rows written by older builds were unreadable (and new rows unwritable) because the additive migration only covered `agent_id` and `hmads_duration_ms`, while the schema and code use `detection_type` and `detection_command`. The migration now covers both, and an unreadable store reports "activity storage unavailable" with the reason instead of an empty activity list. Every DMSS decision also writes one `[dmss-audit]` log line stating whether and why it was recorded.
- **Credential redaction** — environment-prefixed credentials are now redacted, and redaction runs before truncation, so a secret can no longer survive inside a truncated command preview.
- **Refusals are always recorded** — a refusal that never reaches Decim is stored, so a blocked command can no longer leave no trace.
- **DMSS confidence** — the calibrated answer confidence is read from the decision model, and truncated states abstain instead of deciding. `safety.command` outcomes record both the HMADS and DMSS output.
- **Thinking models** — the endpoint ping now reports thinking models as reachable, and an unconfigured decision-model provider is reported clearly instead of failing silently.
- **Escalations** — an auto-forwarded agent reply no longer consumes a pending user escalation, and auto-forwarding is suppressed while a human escalation is pending.
- **Providers** — saving a provider from the form keeps `api_format=claude_cli`.
- **Image generator** — restored the missing `openrouter_enabled` toggle.

### Notes

- Version 1.5.7 was never published. This release supersedes it and is numbered 1.6.0 because it carries breaking surface changes: model types, DMSS configuration, and the removal of `evonic backup --encrypt`, ATG, and `sshc`.

## v1.5.6 — 2026-10-24

*A workplace switcher in the chat header, a redesigned model management experience, TOTP two-factor authentication, and a batch of safety, runtime, and UI improvements.*

### Workplace Switcher

- **Quick workplace switcher** — the chat header now includes a workplace switcher with a searchable picker, so you can jump between workplaces even when you have a long list of them. When the context changes, the chat shows a "Workplace switched" divider and the header chip follows the new workplace.
- **`switch_workplace` tool** — an opt-in tool (agent setting `workplace_switch_enabled`) that lets an agent move itself between workplaces. `action='list'` shows the workplaces the agent may use and which one is current; `action='switch'` moves the agent to a workplace by id or exact name (`'local'` for the local workspace). The switch is persistent and applies to all of the agent's sessions, so agents switch only when the task needs that machine.
- **Workplace-based Portals** — Portals can now be created from existing workplaces only, so SSH and Evonet portals always reuse a configured workplace instead of a standalone credential block.

### Model Management

- **Model cards** — the Models page now presents each model as a card with a one-click **endpoint ping** that sends a short prompt through the model and reports reachability with latency.
- **Provider deletion** — delete a provider together with all of its models, with an impact preview before you confirm. Deletion is blocked while the provider still holds the global default model.
- **AI brand marks** — the model switcher and the Models page show provider brand marks (Claude, OpenAI, Gemini, DeepSeek, and more), so you can tell at a glance which model you're talking to.
- **Per-session model switching** — switch the model for a single chat session from the state panel. The choice is stored on the session only; the agent's primary and fallback models are never touched.

### Safety

- **Verdict provenance** — the thinking timeline now shows who decided each safety verdict: the triggering verdict, the flagged categories, and the real decision maker behind an approval (web, Telegram, WhatsApp, Discord, agent, or timeout).
- **Endpoint connectivity test** — a one-click connectivity check beside the DMSS endpoint field tests the value exactly as typed (even an unsaved edit). The probe is diagnostic only: production decisions, telemetry, and the circuit breaker are untouched.
- **DMSS activity detail modal** — click an activity event to see the recorded (redacted) command preview, how it was detected, and the final decision.
- **Auto-saving configuration** — safety policy and DMSS settings now auto-save as you change them, with a redesigned HMADS and DMSS tab layout.

### Runtime

- **Request budget preflight** — every LLM request is planned against the model's context budget before it is sent. In `enforced` mode (the default), a request that cannot be reduced to fit fails with a clear message instead of a cryptic provider error. Modes are controlled by `REQUEST_BUDGET_MODE`: `off`, `shadow`, `canary`, or `enforced`.
- **Active monitors in the state panel** — the session state panel now lists the session's active monitors, with a detail modal for each one.
- **Rendered Markdown plan modal** — the plan file now opens in a modal with a rendered Markdown preview and an editable tab, so you can read and tweak the plan without leaving the chat.

### Image Generation

- **Portrait and landscape sizes** — all image-generator providers now support portrait (768×1024, 768×1344, 832×1248) and landscape (1024×768, 1344×768, 1248×832) sizes alongside the existing square sizes.

### Evonet

- **Single Portal card** — the GUI now shows a single Portal card with Workplace and Path panels, plus icons per workplace kind.
- **Lighter GUI** — removed idle polling, cancels in-flight dials on shutdown, and prevents UI stalls when switching servers.

### UI & Experience

- **Chat and state panel** — workplace-switched divider, a connection notice above the composer, `ask_user` card docking, collapsed long completed-task lists, improved chat rendering, and refreshed update-banner styling.
- **Settings** — aligned Variables and Plugin Settings headers, tidier Models & Routing and Vision rows, a cleaner combobox focus ring, and a real input field for the `Other` answer in `ask_user` cards.

### Bug Fixes

- **Session state** — fixed session state not loading on initial chat open.
- **Plan command** — fixed CMP being dropped by the plan command.
- **Slash-command hints** — fixed stale slash-command hints.
- **Workplace header** — the header chip now follows an agent-initiated workplace switch.
- **Currency rendering** — fixed currency amounts being mangled by the KaTeX rendering pipeline in chat.
- **Tool errors & artifacts** — fixed structured tool-error rendering and binary artifact writes that exceeded the Evonet read limit.
- **Kanban** — tasks now require an assignee before they can be started.
- **Monitor probes** — monitor shell predicates now run with the agent's declared variables, so a probe that references a token (e.g. `$GITLAB_PAT`) no longer evaluates to an empty value and silently expires without firing.
- **Environment resolution** — consolidated agent-variable environment resolution into one helper shared by the bash tool, the runpy tool, and monitor probes.

### Tests

- Added and stabilized coverage for the slash-command hint, session state handlers, chat-ui.js cache-busting, the ask_user card, chat-ui safety badges, safety-verdict provenance, and per-session model override.

### Notes

- Version 1.5.1 was never published as a separate release; its fixes are included in v1.5.6.

## v1.5.0 — 2026-10-16

*A provider-neutral decision-model runtime, native SystemOne and LiquidAI integrations, a Claude CLI subscription provider, and ElevenLabs text-to-speech.*

### Decision-Model Runtime

- **Provider-neutral runtime** — a new decision-model runtime lets any configured model serve structured decisions through a stable routing contract (`decision-models/v1`). Consumers such as safety checks and task routing call the same invocation and result format no matter which model sits behind them, so you can swap providers without touching consumer code.
- **Endpoint-based routing** — decisions are routed to a specific provider/model endpoint. Point each decision type at the model you want it to use, and change that routing without changing the code that makes the decision.
- **Decision profiles** — a decision profile is a named, versioned bundle that binds a decision type to its schema, primary model, and fallback behavior. Profiles are created, edited, and validated from the administration UI before they go live.
- **Built-in profile templates** — four templates ship preconfigured: `safety.command` (command safety review), `agent.task_complexity`, `agent.path_boundary`, and `agent.goal_completion`.
- **Activity observability** — every decision invocation is recorded with timing, fallback, and result metadata, so you can see which model answered, how long it took, and whether a fallback kicked in.
- **Bounded Playground** — a safe, inference-only Playground lets you test a profile with sample payloads before wiring it into production. Playground runs never touch production activity or state.

### New Providers & Integrations

- **SystemOne** — native decision-model integration. SystemOne endpoints can now serve decision profiles directly.
- **LiquidAI** — the LiquidAI d1-3B model ships as a built-in model (`systemone/LiquidAI-d1-3B`) that is selectable without extra connection data.
- **DMSS → safety command profile** — DMSS migrated to the new decision-model runtime and now runs as the built-in `safety.command` profile.
- **Claude CLI subscription provider** — a new **Claude CLI** API format drives the official `claude` CLI in print mode, so you can use an existing Claude subscription (Pro/Max) without an API key. Log in once with `claude auth login`; Evonic spawns the CLI per request and never reads or stores its OAuth tokens. Native image input is supported, and the CLI’s built-in tools, MCP servers, and session persistence are disabled so Evonic stays in charge of the agent loop.
- **ElevenLabs text-to-speech** — the text-to-speech skill now supports ElevenLabs alongside Google Gemini, OpenAI, and OpenRouter.

### UI & Experience

- **Panel-button edit mode** — panel buttons now support an edit mode for renaming and deleting actions.
- **Editable evaluation model names** — evaluation model names can now be edited directly in the UI.
- **Attachments enabled by default** — newly created agents now have attachments enabled by default (up to 20 MB), so files sent through a channel are immediately available to the agent.
- **Improvements** — provider diagnostics, decision-profile save feedback, dark-mode contrast, session follow-up navigation, task-progress display, and restart-ready realtime chat notifications.

### Evonet

- **Release archive targets** — new `make release` and `make release-all` targets build per-platform release archives with checksums.
- **Event-driven GUI log flusher** — the Evonet GUI now flushes logs on events instead of polling, reducing idle work.

### Bug Fixes

- **OpenCode Go & Zen session headers** — fixed OpenCode Go and Zen requests to send their session header.
- **Coverage restored** — restored green coverage for model routing, decision-runtime paths, vision fallback settings, the Claude CLI provider, and decision-profile APIs.

### Tests

- Added regression coverage for decision profiles, decision runtime and routing, Claude CLI image support, vision fallback settings, panel actions, and Evonet log flushing.

### Notes

- The DMSS provider endpoint remains an administrator-configured integration. The previously accepted residual endpoint-egress risk remains subject to authenticated administrative access.

## v1.4.0 — 2026-10-10

### UI/UX Refresh (14)

- **Dark Palette** — new dark theme across chat, agent, session, evaluation, dashboard, user, and settings pages.
- **Mobile Navigation** — responsive navigation for mobile devices.
- **Keyboard Shortcuts** — improved keyboard accessibility and navigation.
- **Toast Notifications** — modern toast alerts for user feedback.
- **Comboboxes** — new combobox UI components for selection.
- **State Panels** — visual panels showing agent and session state.
- **Generated Default Avatars** — automatic avatar generation for new agents.
- **Admin Theme Improvements** — session state header, theme presets, refreshed Safety and Users settings.

### Safety (5)

- **Consolidated Config Surface** — new **System > Safety** page with persistent policy controls, provider-neutral decision-model safety guard, provider health status, and activity telemetry.
- **DMSS Diagnostic Tester** — bounded diagnostic tester with ready-to-submit sample payloads, improved dark-mode UI, endpoint controls, failure-path handling, and KPI spacing.

### New Skills & Features (2)

- **Text-to-Speech (TTS)** — new skill supporting Google Gemini, OpenAI, and OpenRouter providers.
- **Durable `/goal`** — persistent goal state visible to agents.
- **Session Summary Compaction** — compacted session summaries for efficiency.
- **Active Monitor Conditions** — monitor conditions visible in chat state.
- **Proactive Context Compaction** — context compaction based on model capacity and token usage.
- **Session State Header** — new header showing session state in admin UI.

### Bug Fixes (10+)

- **Pairing** — stabilized direct-channel pairing approval, increased pairing-code entropy, fixed tests.
- **Kanban** — fixed stale task-resume handling, paused boards prevent scans.
- **WhatsApp** — fixed bridge shutdown/restart handling, dark-mode disconnect banners.
- **UI** — fixed structured tool-error rendering, session-summary editing, image artifact filename collisions.
- **ComfyUI** — fixed workflow-name handling, metadata generation, added cross-platform launcher locking, Windows virtual-environment detection.
- **Renderer** — improved tool-result dependency loading, Explorer compatibility with shell `rg` wrappers.
- **DMSS** — improved settings and diagnostic behavior.

### Image Generation (1)

- **ComfyUI** — new provider with portrait/landscape sizes, workflow templates, prompt injection protection, and provider discovery.

### Tests

- Expanded Safety and DMSS API/UI coverage, including diagnostic timeout, HTTP error, malformed response, rate limit, and empty payload.
- Added regression coverage for pairing, renderer tool-result helpers, theme-aware disconnect banners, and Kanban task resume behavior.

### Notes

- The DMSS provider endpoint remains an administrator-configured integration. The residual endpoint egress risk was reviewed and explicitly accepted for this release because changes require authenticated administrative access.

## v1.0.0 — 2026-07-17

*Stable Release*

### Core Architecture (4)

- **CMP (Context Memory Path)** — a standardized protocol for managing agent memory state, enabling consistent context injection and structured recall across diverse LLM providers.
- **ATG (Atomic Task Graph)** — a new way to represent complex goals as a DAG of atomic tasks, allowing agents to reason about dependencies, parallelize execution, and track granular progress.
- **Bubblewrap Sandbox** — integrated `bwrap` (Bubblewrap) as a first-class workplace type, providing high-performance, hardware-isolated sandboxes with precise filesystem and network controls.
- **Plugin Lifecycle System** — a formalized system for plugin initialization, runtime management, and graceful shutdown, ensuring stability and resource cleanup.

### Agent Capabilities (5)

- **OpenAI Codex Integration** — native support for Codex-optimized workflows, including "Chain-of-Thought" thinking bubbles that surface the agent's internal reasoning process before the final output.
- **WhatsApp Multi-Agent Support** — expanded WhatsApp integration to support shared channels, concurrent number handling, and multi-agent coordination within a single chat thread.
- **MCP Client Integration** — full support for the Model Context Protocol (MCP), allowing Evonic agents to connect to external MCP servers and utilize a vast ecosystem of standardized tools and resources.
- **Enhanced Evaluator** — expanded the evaluation system to support complex cross-session metrics and automated regression testing for agent prompts.
- **Drag-and-Drop File Upload** — streamlined file handling with direct drag-and-drop support in the chat UI, instantly making files available in the agent's workplace.

### UI & Experience (4)

- **New Panel UI** — a redesigned dashboard featuring a modular panel system for easier access to logs, state, and configuration.
- **Background Process Manager** — a dedicated UI for monitoring and managing `/detach` jobs, providing real-time status and one-click termination.
- **Agent Detail Redesign** — a complete overhaul of the Agent Detail page, organizing tools, knowledge, and configuration into a more intuitive, tabbed interface.
- **Improved Navigation** — global search and quick-jump shortcuts for faster navigation across the agent ecosystem.

### Tools & Commands (6)

- **New Tools** — added `send_channel_message` for targeted external communication, `list_sessions` for session discovery, and **Transcribe Audio** for native voice-to-text processing.
- **`/dump` Command** — export the current session state as a JSONL file for audit, debugging, or migration.
- **`/clear` (with Archive)** — clearing history now automatically archives the session to a secure database, preventing data loss.
- **`/unfocus` Command** — instantly break an agent out of a failed or stuck focus loop to resume general interaction.
- **Improved Slash Command Discovery** — contextual help and auto-completion for all available slash commands.
- **Session Recovery** — ability to restore archived sessions directly back into the active chat.

## v1.1.0 — 2026-07-31

*Reliability & Delivery — 194 commits*

### Platform Reliability (4)

- **Persistent Docker Sandbox** — sandbox containers now survive across sessions and server restarts, eliminating redundant image rebuilds and preserving package installations between conversations.
- **WhatsApp Safe Delivery** — global safe-delivery configuration with an outbound dispatcher, throttled queue preservation, and zombie-connection auto-recovery for the WhatsApp bridge, ensuring messages are delivered even under unstable network conditions.
- **Global Default Model Fallback** — a new `default_model_fallback_id` setting lets you define a platform-wide fallback model that all agents inherit. The `/model` slash command now shows whether the active model came from a fallback chain.
- **Timezone Validation** — the `EVONIC_TIMEZONE` setting is now properly persisted through `run_setup`, ensuring timezone configuration survives server restarts.

### Agent & Developer Experience (4)

- **Guided Slash Commands** — slash commands now expose parameter metadata (`parameters`, `accepts_args`, `to_dict`) with live frontend hints and autocomplete for `/clear`, `/model`, and other commands. No more guessing what arguments a command accepts.
- **Slash Command Controls** — per-agent `hidden_slash_commands` and `disabled_slash_commands` settings in the Settings tab give you fine-grained control over which commands each agent can see and use (#728).
- **Agent JSON Export/Import** — full agent portability: export any agent as a validated JSON file and import it into another Evonic instance. All configuration, tools, skills, and prompts are preserved.
- **Super Agent Skill Assignment** — super agents now use selective skill assignment (#739) with a dedicated doctor migration, replacing blanket authorization bypass with precise, auditable control.

### Vision & Model Improvements (3)

- **Vision Pipeline Fallbacks** — a secondary vision fallback model (configurable via environment variables and the Web UI) and a restored third vision model fallback ensure image processing never stalls. Non-JPEG/PNG images are auto-converted and large images are compressed before processing.
- **`describe_image` Rate-Limit Resilience** — the built-in image description tool now falls back on both rate limits and transient errors, keeping vision-enabled agents functional under load.
- **Evaluation Model Setting** — a dedicated, configurable evaluation model for the evaluator pipeline (#732) lets you choose the best model for scoring accuracy independently from the agent's chat model.

### Plugin Features (3)

- **Workflow Guard Plugin** — reusable failure thresholds, hard locks, and an escalation outbox provide production-grade failure handling for multi-step workflows.
- **Panel Plugin `confirm_dialog`** — action buttons in the Panel UI can now trigger confirmation dialogs, preventing accidental destructive actions.
- **Photo Validation API** — a stateless photo validation endpoint with a model index, reason codes, and secret-free token verification for programmatic image verification.

## v1.1.2 — 2026-08-02

*Agent State Lifecycle & Kanban Workflow — 25 commits*

### Agent Core (2)

- **AgentState Task Lifecycle (#742–746)** — the agent runtime now enforces proper task lifecycle transitions in the tool loop. Execution paths are synchronized across concurrent operations, live task feedback streams through the UI, the Vault Janitor receives scheduling controls for cleanup operations, and stale task state self-heals on session wake — so agents no longer pick up abandoned tasks from previous sessions.
- **Explore Tool Regression Fix** — eager skill tools (such as Explore) are now protected from mid-turn tool pruning in the LLM loop, restoring reliable availability of the Explore tool.

### Kanban (1)

- **Kanban Attachments** — image and comment attachments are now supported on kanban tasks. The task image picker has been modernized, the AI task enhancer outputs in English, and task creator controls have been restored (#734, #739, #740, #741).

### UI & Reliability (2)

- **Viewer Copy Buttons** — code-block copy buttons are now available in article, document, and artifact viewers (#735).
- **Settings & Reliability** — vision model dropdowns are now grouped under a dedicated Vision Models section with a mobile overflow fix (#737). The agent sidebar no longer drops busy events during page-load races (#738). Corrupted quotes in the evaluate settings template have been repaired.

## v1.2.0 — 2026-08-14

*Agent State Lifecycle & Kanban Workflow — 25 commits*

### Agent & DX (3)

- **Background Job Visibility & Monitors** — you can now see which background jobs are still running, opt in to per-job completion monitors, and receive a notification in the originating chat when a job finishes. Combined with `/detach`, this closes the loop on long-running work without ever blocking the conversation.
- **Keyed Memory Supersession** — long-term memory now supports durable, keyed facts. Re-recording a fact under the same key automatically supersedes the stale value, so agents remember current facts instead of accumulating outdated duplicates.
- **Panel Slash-Command Bindings** — panel actions can be bound to custom slash commands, giving operators a chat-native shortcut for panel-triggered operations.

### WhatsApp (1)

- **Shared-Channel Routing & Identity** — shared WhatsApp channels gain explicit routing controls and sender identity resolution, and agents can be restricted to direct-message-only messaging. Attachments, documents, status broadcasts, and newsletters are handled more reliably, and shared-channel sender expiry is enforced.

### Approvals & Models (2)

- **Dangerous-Code Highlighting** — approval prompts now highlight the potentially dangerous parts of a code block, so you can see exactly what you're approving at a glance.
- **Per-Call LLM Retry Override** — the retry budget for an LLM call can be overridden per invocation, giving fine-grained control over transient-error retrying beyond the global maximum.

### Viewer & Dependencies (2)

- **Plan-File Viewer Tabs** — the plan-file viewer now offers both a rendered-Markdown view and a source-editing tab, so you can read plans cleanly or adjust them directly.
- **Headless QR Decoder** — ID-card processing now runs a headless QR decoder dependency, enabling QR-based card reads without a GUI runtime.

### Reliability (internal)

- Fixed background-job command parsing and restored job-exit notices.
- Improved Codex stream failure reporting and provider/SSE diagnostics, including correct identification of the failing vision model.
- Enforced external-channel file delivery and blocked local filesystem paths from chat links.
- Corrected workspace and tunnel file handling, including remote binary reads and virtual-path policy enforcement.
- Corrected scheduler tidy timing, constrained Explorer cancellation, and oversized-output handling.

## v1.3.0 — 2026-10-05

*Agent templates, configurable image generation, a persistent realtime telemetry layer, and a Finder-style Artifacts tab.*

### Agent & DX (4)

- **Agent templates** — a new template layer for building agents from parameterized blueprints. Create, edit, validate, and simulate templates as JSON in two storage forms (single-file `agent_templates/<id>.json`, or a directory `agent_templates/<id>/`). A Templates gallery, a per-template editor with a live simulation panel, and one-click instantiation into a real agent are all part of the Agents interface.
- **Configurable image generation** — generate images through Google Gemini, OpenRouter, ComfyUI, or local providers, with per-provider controls and JPEG output support.
- **Persistent realtime delivery & telemetry** — a durable realtime layer for chat, session state, and lifecycle updates, with event replay and automatic recovery from abandoned turns.
- **Finder-style Artifacts tab** — the agent Artifacts tab is now Finder-style, with icon and list views, image previews, source cleanup on save, and tighter per-agent access controls.

### Kanban (2)

- **Tool-activity title flash** — a task's title flashes (yellow, ~1s by default) every time the assigned agent calls a tool, driven by the durable `kanban` realtime (SSE) channel, so live work is visible on the board.
- **Reliable scanner & follow-ups** — the follow-up comment scanner now schedules reliably, and attachments on comments are forwarded to follow-up runs.

### Plugins (3)

- **Plugin detail tabs** — plugins can ship `<slug>_tab.html` templates that appear as extra tabs on the plugin detail page, lazily initializing through `window.tabInit_<slug>()`.
- **Endpoint discovery & pagination** — plugin REST endpoints now support discovery and paginated listings for large result sets.
- **Interactive multiple-choice prompts** — agents can pause mid-turn and ask users multiple-choice questions rendered as interactive cards (via the `ask_user` plugin); the answer returns to the agent as the tool result.

### Reliability & Security (7)

- **Fallback-model retries** — shared LLM callers (task & CMP classifiers, plugin helpers, dashboard enhancements) now retry once on the configured fallback model when the primary model fails.
- **Comment follow-up retries** — a failed follow-up classifier no longer counts as "no follow-up needed"; the comment stays unconsumed and is retried instead of being discarded.
- **Global default model fallback** — the platform default fallback model is now `deepseek/deepseek-v4-flash`.
- **Root filesystem scan guard** — `find /` and `tree /` now trigger a performance approval. The guard is switchable via the *Root Filesystem Scan Guard* toggle in System → Settings, or the `RFS_GUARD_DISABLED=1` env var (`config.ROOT_FS_SCAN_GUARD_ENABLED`).
- **Authorization-block logging** — blocked authorizations are now logged for easier auditing.
- **Tighter tool & file handling** — strengthened tool pruning, artifact tool locking, file sending, inbound attachment naming, vision file access, and sandboxed template simulation.
- **WhatsApp reliability** — improved group approval handling, location shares, attachment viewing, and routing/session reliability.

### Fixes (1)

- **Chat typography** — corrected chat message size hierarchy (rem-based sizing) for consistent, readable message scaling.

### Verification

- `pytest unit_tests/ -v`: 2637 passed, 123 skipped, 9 subtests passed.
- `pytest plugins/kanban/tests/ -v`: 156 passed.

## v0.8.0 — 2026


*192 commits, 82 changes*

### New Features (7)

- **Evomem Knowledge Graph Memory** — a comprehensive long-term memory engine with primary and fallback storage backends, knowledge-graph integration, and semantic recall. Agents now remember facts across conversations and can traverse relationships between entities, making them genuinely stateful over time.
- **KB System v2** — three new tools deepen the knowledge base experience: a graph traversal tool lets agents follow wiki-link connections between KB documents, enhanced listing surfaces staleness and graph-awareness metadata, and a canonical `_kb_index.md` index keeps the knowledge graph navigable. Agents also receive coaching prompts to maintain KB graph links automatically.
- **Sub-Agent System** — the `/sub` slash command lets you spawn sub-agents directly from chat for parallel work. Sub-agents execute without planning delays, deliver responses through inter-agent forwarding, and are protected by naming-pattern enforcement. Two new settings — `inter_agent_clear_context` and `builtin_tools_enabled` — give fine-grained control over agent behavior.
- **`/detach` Slash Command** — move long-running background processes (builds, downloads, compilations) out of the agent loop so you can keep chatting while work continues. Progress is tracked persistently and the agent notifies you when the job completes.
- **`/investigate` Slash Command** — inspect any agent's context from chat with `/investigate <agent-id> <context>`, surfacing session state, tool configuration, and runtime diagnostics without leaving the conversation.
- **Syntax Highlighting & Rich Terminal in Chat** — code blocks now render with syntax highlighting via highlight.js. Bash execution output appears in a dark terminal-styled block. Copy buttons appear on code blocks and blockquotes. A live artifacts strip appears between thinking and final response.
- **Kanban Task Workflow** — tasks now carry a `created_by` owner column with owner-based delete permission. `task_id` is returned at the top level of creation responses. Agents auto-post their final answer as a kanban comment when a task completes.

### Plugin Features (3)

- **Token Monitor** — per-agent and per-model-source token usage tracking with a cost dashboard, giving visibility into LLM spending across all agents (token-monitor plugin).
- **Evonet Multi-Server Manager** — a dropdown UI and server manager GUI for the Evonet connector, letting you switch between multiple remote devices without reconfiguration (evonet plugin).
- **Evonet Exactly-Once Execution** — tool execution across WebSocket reconnects is now idempotent, preventing duplicate command runs when the tunnel re-establishes (evonet plugin).

### Enhancements (32)

- **Flat Repository Architecture** — the legacy supervisor daemon, release-mode detection, and multi-directory app-root resolution have been removed. The codebase now follows a flat single-repo structure, simplifying deployment paths and eliminating an entire class of path-resolution bugs.
- **Security Hardening Suite** — API rate limiting protects all endpoints with tiered limits and atomic enforcement. Security audit logging records authentication and authorization events for forensic traceability. User blocking prevents abusive accounts from accessing the platform. Login rate-limiter state persists across restarts via SQLite.
- **PromptPurify ML Always-On** — the L5e injection guard classifier now runs unconditionally, catching prompt injection patterns that regex-based guards miss, with a false-positive fix for benign security terminology.
- **PEM Private Key Detection** — the platform detects when private keys appear in tool output or file operations and routes through a user approval flow, preventing accidental key exposure to LLM providers.
- **Workspace Boundary Enforcement** — the Read, Grep, and Glob tools now enforce workspace directory boundaries, preventing agents from reading files outside their sandbox.
- **Session Archive** — `/clear` data is now archived to a dedicated `session_archive.db` instead of being permanently deleted. Recover cleared conversations when needed.
- **`agent_info` Tool** — agents can inspect any other agent's full configuration (tools, skills, channels, KB, artifacts, models) from within a conversation, enabling self-diagnostic workflows.
- **`fetch_artifact` Tool** — the reverse of `save_artifact`: agents can fetch files from the host artifacts directory back into the sandbox for inspection or processing.
- **Collapsible Inter-Agent Messages** — `[AGENT/...]` messages in chat now collapse into a compact header, reducing visual noise in multi-agent conversations.
- **Injected System Variables** — `` placeholders in system prompts are expanded from message metadata, enabling dynamic prompt injection per conversation turn.
- **CRUD Rate Limit Raised** — the CRUD endpoint rate limit increased from 30 to 120 requests per minute, reducing friction during bulk operations.
- **Blocked User Admin UI** — an admin interface for viewing and managing blocked users, integrating with the user-blocking enforcement system.
- **Public History Warning** — a warning dialog informs users before they enable public session history, preventing accidental exposure of private conversations.
- **Performance: Chat Messages Index** — a composite database index on `(session_id, created_at DESC)` accelerates message pagination queries.
- **Doctor Improvements** — five new diagnostic sections: evomem safety check, promptpurify model check, list_artifacts consistency, asset build check, and LLM provider check (now optional). Doctor also suggests `--fix` commands after running.
- **Tailwind CSS v4 Build Pipeline** — a `build_tailwind.sh` script builds the UI stylesheets from the Tailwind v4 source, replacing ad-hoc CSS management.
- **Process Tracker Hardening** — enhanced process group and container cleanup for both local and Docker backends, reducing orphaned process leaks.
- **Avatar Compression** — avatars are now stored with compression variants, reducing bandwidth and improving load times on slow connections.
- **Active Session Indicator** — a green gradient on the sidebar highlights which agent session is currently active, so you always know where the conversation is happening.
- **Kanban Skeleton Loading** — the Kanban board shows animated skeleton placeholders while tasks load, giving immediate visual feedback instead of a blank screen.
- **Lightbox Filename Overlay** — image filenames appear in the lightbox overlay for quick identification when browsing multiple images.
- **Knowledge Tab Searchbar** — a search bar on the agent detail Knowledge tab lets you filter KB documents by name without scrolling through the full list.
- **`/cd` and `/cwd` for Remote Workplaces** — the directory navigation slash commands now work with agents on remote or tunnel-connected workplaces.
- **Attachment Info Injection** — file path metadata is injected into agent context when files are uploaded via the web chat UI.
- **Resume Evaluation** — the evaluation system now accepts domain-level input for more accurate session resumption.
- **Image Serving Concurrency** — images and avatars are served concurrently with caching, improving page load performance.
- **Sub-Agent Direct Execution** — sub-agents skip the planning phase and execute directly, reducing turn latency for delegated tasks.
- **Summarizer Filters** — `bash_exec` and `slash_command` messages are filtered from recap and summary context, keeping recaps focused on conversation content.
- **Fallback Model Reset** — the active fallback model flag resets on inter-agent clear, preventing stale model assignments.
- **Built-In Tools Toggle** — each agent can now independently enable or disable built-in tools via an advanced setting, rather than a global flag.
- **Bash Command Param** — the bash tool now supports a `command` parameter for direct command execution alongside the existing `script` parameter.

### Bug Fixes (43)

- **More Robust Image Attachment Handler** — the image feed is decoupled from the LLM pipeline. A dedicated `describe_image` tool gives agents control over when and how images are processed, fixing inconsistent image handling across different models and providers.
- **SSE Connection Storm** — stale connection counts now reset on startup, and the connection cap was raised, stopping the `too_many_sse_connections` error storm that flooded logs.
- **SSE Exponential Reconnect** — the SSE client uses exponential backoff for reconnects, preventing connection-limit exhaustion during network interruptions.
- **SSE Chat Sequence Gaps** — a contiguous `_chat_seq` counter in the unified chat producer eliminates phantom gap-fill requests that caused duplicate message rendering.
- **Intermediate Response Chunks** — `response_chunk` events no longer prematurely end the live turn, fixing truncated agent responses mid-generation.
- **Sidebar Layout** — the sidebar now uses absolute positioning anchored to the app shell, filling the full viewport height without empty space, and works correctly on mobile.
- **Download Button Position** — the chat image download button moved from top-right to top-left, no longer overlapping with image content.
- **Phantom Turn Resumption** — the `system` message type is now included in unreplied-type checks, preventing phantom turn resumption after specific events.
- **Injection Guard False Positive** — a P0 false positive on benign security terminology (e.g., "bypass" in normal context) has been eliminated.
- **Qwen Parser Validation** — extracted tool-call identifiers from Qwen models are now validated, preventing corrupted parameter injection.
- **Gemma4 Parser Fallback** — the LLM loop checks for Gemma4 parser availability before falling back to Qwen, fixing parse failures on Gemma models.
- **Orphaned Tool Calls** — the tool-call repair logic now properly restores orphaned calls, preventing HTTP 400 "insufficient tool messages" errors.
- **Loop Detection Forwarding** — force-stop termination from loop detection now properly forwards to the delegating agent.
- **Calculator Routing** — the calculator tool routes to the real math backend instead of a broken Python mock.
- **CRUD Rate Limit Race** — `check_rate_limit` is now atomic, eliminating UNIQUE constraint violations under concurrent requests.
- **Chat Reads Exclusion** — cheap chat read/poll requests are excluded from the 10/min chat rate-limit tier, preventing rate-limiting of normal browsing.
- **CSRF Cookie SameSite** — the CSRF cookie `SameSite` attribute changed from `Strict` to `Lax`, fixing cross-origin navigation issues while maintaining protection.
- **CRLF Sanitization** — carriage-return characters in URL parameters are sanitized, preventing HTTP header injection.
- **Health Endpoint Redaction** — Docker version and disk usage details are redacted from `/api/health`, closing an information disclosure vector.
- **Approval Flow** — `approval_resolved` events now emit before re-executing approved tools, preventing race conditions in the approval workflow.
- **Kanban Avatars** — agent avatars now display correctly on the Kanban board, with initial-based fallbacks for agents without custom avatars.
- **Kanban Sub-Agent Tasks** — parents can update sub-agent tasks, sub-agents can update parent-assigned tasks, and unassigned task status updates are properly guarded.
- **Sub-Agent Session Index** — the session index now records the sub-agent's own ID instead of the parent's, fixing session lookup for sub-agent conversations.
- **Sub-Agent Artifacts** — artifact tools and routes for sub-agents correctly use the parent agent's ID, ensuring artifacts are accessible.
- **`/sub` Command Visibility** — super agents can now see and use the `/sub` command, and it's listed in `/help`.
- **Evonet Ping/Pong** — ping and pong control frames are no longer dispatched as RPC requests, preventing spurious errors in evonet logs.
- **Evonet Shell Environment** — `exec_bash` and `exec_python` on remote devices now honor the user's shell environment variables.
- **Doctor evobrain→evomem Rename** — the doctor command check uses the correct `evomem` binary name after the codebase-wide rename.
- **Doctor list_artifacts Check** — a new doctor section detects when the `list_artifacts` tool is missing from agents that have `save_artifact`.
- **Scheduler Timezone** — deterministic timezone handling prevents UTC-conversion errors that caused schedules to fire at wrong times.
- **Double Slash Command Response** — race conditions between SSE and POST delivery no longer produce duplicate slash command responses.
- **Lightbox Single Image** — prev/next navigation buttons are properly hidden when the lightbox contains only one image.
- **Lightbox Navigation** — prev/next now works correctly across image artifacts, not just chat-embedded images.
- **Mobile Image Overflow** — `max-width:100%` on chat image skeletons prevents horizontal overflow on mobile screens.
- **CTRL+G Quick Search** — agent search is now case-insensitive, searches by both ID and name, and the modal position is lowered for better reachability.
- **Sidebar Height Fixes** — multiple iterations corrected the sidebar height from `100vh` through `calc(100vh - 100px)` to the final `calc(100vh - 56px)` with absolute positioning.
- **File Upload Context** — file paths are now injected into agent context when files are uploaded via the web chat UI.
- **Skills Tab Toasts** — persistent "Saved!" labels in the Skills tab are replaced with proper toast notifications.
- **Tool ID Encoding** — the `toolId` parameter is now properly encoded in the `editTool` API call, and alerts are replaced with toast notifications.
- **Evomem Recall Fields** — recall field normalization and capture title sanitization prevent YAML frontmatter parse errors in memory entries.
- **Secret Key Detection Tests** — pre-existing test failures in the secret key leak detection suite have been fixed, and tests are converted to proper pytest format.

For the complete list of commits, see the [GitHub release](https://github.com/anvie/evonic/releases/tag/v0.8.0).

## v0.7.0 — 2026

*158 commits, 82 changes*

### New Features (10)

- **Image Lightbox** — full-featured image viewer with prev/next navigation, thumbnail sizing, and download button for chat images and artifacts. Browse visual content inline without leaving the conversation.
- **Anthropic API Format Translation** — the LLM client now translates between OpenAI and Anthropic API formats, configurable per-model via an API format dropdown in the model modal. Connect Claude and other Anthropic-compatible models natively without a proxy.
- **Per-Agent Run-As-User Isolation** — configure a Linux user per agent for bash and runpy execution, with environment variables preserved across sudo boundaries. Each agent runs sandboxed under its own OS account.
- **Ctrl+G Agent Quick Search** — keyboard-driven overlay for instant agent search and navigation. Type a partial name and jump directly to any agent without touching the mouse.
- **Scheduler Auto-Extend Trigger** — new trigger type that automatically extends running schedules, enabling perpetual scheduling patterns without manual renewal.
- **List Artifacts Tool** — new tool lets agents browse their artifact directory. Automatically granted to any agent that has the `save_artifact` tool.
- **Agent Sidebar Unread Indicators** — a blue dot and selection ring on sidebar avatars show which agents have pending responses, so you never miss a completed task while browsing elsewhere.
- **`/shutdown` Slash Command** — super agents can cleanly shut down the entire Evonic server from within a conversation, no terminal access needed.
- **Workplace CLI Subcommand** — manage workplaces from the command line with `evonic workplace`: list, inspect, and configure workplaces without the web UI.
- **Scheduler Log Tab** — the scheduler detail view now includes activity execution details, captured output, and timing for each scheduled run, making it possible to troubleshoot failures directly from the UI.

### Plugin Features (2)

- **Exa-Search** — AI-powered web search capability for agents, enabling real-time information retrieval from the internet with structured JSON output and semantic content extraction (exa-search skill).
- **Obscura** — lightweight headless browser for web scraping, JS rendering, CDP server (Puppeteer/Playwright), and MCP server. A lighter alternative to PinchTab with no dependencies and a single binary (obscura skill).

### Enhancements (34)

- **Realtime SSE Consolidation** — five separate realtime event streams merged into one unified SSE endpoint, reducing browser connection overhead and eliminating race conditions between event sources.
- **PROMPTPurify L5e Injection Guard** — a compact ML classifier runs as a second-pass injection guard, catching prompt injection patterns that regex-based guards miss.
- **CSRF Protection** — double-submit cookie pattern protects all state-changing endpoints against cross-site request forgery attacks.
- **Auto-Assign Non-Lazy Skill Tools** — when a non-lazy skill is assigned to an agent, its tools are now automatically registered without manual assignment.
- **Evonic Doctor Consistency Checks** — two new diagnostic checks detect orphaned tool assignments with `--fix` support for auto-correction.
- **Stale Session Injection Detection** — the runtime detects stale agent sessions and injects a staleness-aware prefix to keep the agent grounded. Configurable per-agent.
- **Save Artifact Source Path Routing** — artifacts can now be saved directly from file paths through sandbox and tunnel backends, eliminating the base64 bottleneck for large files.
- **Evonet.md Default KB** — new super agent setups ship with `evonet.md` as a default knowledge base.
- **In-Place Agent Switching** — navigating between agents now swaps content without a full page reload, reducing wait time when bouncing between agents.
- **Unified Chat State/Summary** — `/chat/state` and `/chat/summary` merged into a single API call, halving network overhead on every chat turn.
- **Configurable Sidebar Agent Limit** — maximum visible agents in the sidebar is now configurable from System Settings.
- **Server-Side Search/Filter** — agent search and filtering moved to the backend, fixing search that only matched the currently visible page.
- **Avatar Initials** — agents now display colored name-initial circles instead of generic placeholder icons.
- **Chat Image Download Button** — every image in chat messages now has a download button overlay for one-click saving.
- **Build Operations Rule Injection** — agents with bash or runpy tools automatically receive instructions to run compilations inside tmux or screen sessions.
- **Artifacts Pagination** — the artifacts tab now paginates large collections with server-side search and filtering.
- **KB File Modal Auto-Grow** — the KB file editor textarea now auto-grows to fit content, eliminating nested scrollbars.
- **cat_file_bytes Streaming Transfer** — file transfers across all backends use streaming, supporting larger files without temporary disk copies.
- **Smart Quote Normalization** — curly/smart double quotes normalized before markdown parsing, preventing broken formatting from copy-pasted text.
- **Scheduler Full Output Capture** — `session_prompt` output now fully captured and visible in the scheduler detail view for troubleshooting.
- **Summarization Diagnostic Logs** — skip reasons logged when summarization is bypassed.
- **Stale Boundary Event Stripping** — stale boundary events stripped from `/chat/events` to prevent ghost thinking bubbles after `/clear`.
- **Memory NULL-Dimension Backfill** — existing memories without dimension vectors backfilled so conflict detection catches all duplicates.
- **Relative Avatar Path Storage** — `avatar_path` stored as relative for backup/restore portability across deployments.
- **Telegram Auto-Populate Display Name** — agent display name automatically populated from Telegram profile data on first connection.
- **`sudo -E` Environment Preservation** — environment variables survive sudo elevation when running commands with `run_as_user`.
- **Toast on Agent Enable/Disable** — enabling or disabling agents now shows a toast confirmation.
- **Python `-c` Instead of Heredoc** — bash execution uses `python -c` to keep stdin available for interactive `input()` calls.
- **Download Button Repositioned** — chat image download button moved to top-right overlay.
- **Allow Soft-Switch to/from Super Agent** — sessions no longer reject mode/agent change when switching to or from the super agent.
- **Workplace Detail Tab Alignment** — workplace detail page tabs now match agent_detail styling.
- **Slow-Request Logging** — requests exceeding 500ms logged with full path and timing for bottleneck identification.
- **Verbose Logging by Default in CLI** — CLI mode now matches GUI log output verbosity.

### Performance (11)

- **Agent Detail Page Speedup** — eliminated database write contention and redundant queries on agent detail page loads.
- **SQLite Performance Tuning** — WAL mode, synchronous, and cache size PRAGMAs tuned for the platform's read-heavy workload.
- **Buffer Events.Log Writes** — event log writes buffered to reduce filesystem directory churn.
- **Cache `app_settings`** — SettingsMixin caches app_settings to avoid hitting the database on every page load.
- **Strip Empty Tool Descriptions** — OpenAI tool definitions omit empty description strings, reducing token overhead.
- **DB Connection Lifecycle** — connections closed after requests to prevent WAL checkpoint stalls and file descriptor exhaustion.
- **Compiled Regex + Tool JSON Cache** — regex patterns compiled at module level and tool JSON cached with mtime invalidation.
- **Lazy Image Loading with Skeleton Shimmer** — chat images load on-demand with skeleton shimmer animation placeholders.
- **O(log N) Event Boundary Lookup** — bisect-based boundary search in `get_events_in_range` for faster event retrieval.
- **LLM Client Settings Cache** — context_length, prompt_buffer, and max_retries cached with 30s TTL.
- **Skill Manifest & Tool-Def Parsing Cache** — skill manifest JSON and tool-def parsing cached to avoid repeated filesystem reads.

### Bug Fixes (36)

- **Sidebar prevents empty chat space** — max-height and `align-self: flex-start` on the sidebar container stops it from pushing empty space into the chat room.
- **PID start conflict** — single-instance prevention uses `flock` for atomic PID file access, fixing race conditions between parallel starts.
- **10 CI test failures resolved** — MagicMock leak across tests, API delete endpoint handling, PID file cleanup, and `_tlocal`→`_tls` typo all fixed.
- **Default KB not copied on web agent creation** — new agents created via the web UI now properly receive default knowledge base files.
- **mkToggle race on agent pages** — rapid-toggle race condition on agents, plugins, and skills page toggles fixed.
- **Native `confirm()` replaced** — eager skill activation uses Evonic showConfirm() instead of browser's native confirm().
- **Browser autofill on search inputs** — autocomplete disabled on all search fields to prevent browser autofill.
- **Continuation nudge disabled** — auto-continuation prompt injection deactivated.
- **`/summary` accurate when summary unchanged** — slash command returns the correct message instead of a misleading error.
- **Missing `clear_all_memories`** — `/clear-memory` slash command now properly removes all memories.
- **Contiguous per-session chat sequence** — sequence numbers contiguous per session, preventing SSE from seeing phantom gaps.
- **`/summary` AttributeError fix** — resolved `AttributeError` crash in agent runtime.
- **Artifacts tools managed by feature toggle** — artifact-related tools controlled by the plugin feature toggle system.
- **Persistent 'Saved!' label replaced** — Tools tab uses disappearing toast notifications instead of a static label.
- **Path traversal escape in portal resolution** — path resolution hardened against directory traversal attacks.
- **`save_artifact` error message improvements** — five fixes for unclear error messages.
- **`read_file` directory error** — returns an actionable message when targeting a directory.
- **Auto reply-back removed** — inter-agent auto-reply removed to prevent infinite ping-pong loops between agents.
- **`str_replace`/`patch` smart-quote robustness** — curly/smart double quotes no longer break `str_replace` and `patch`.
- **Flash-of-border on non-remote agent badge** — chat header badge no longer shows a brief border flash.
- **Lightbox window scope** — Lightbox exported to window scope so artifacts tab and non-chat views can invoke it.
- **SSE/polling leak on navigation** — SSE and polling connections properly closed on page navigation.
- **Injection guard false positive** — base64-encoded file paths in CLI output no longer trigger the injection guard.
- **web_test bubble popup navigation** — notification bubble from web tests navigates to agent detail instead of sessions page.
- **Badge visibility for local agents** — workplace type badge resets className instead of using `classList.add`.
- **Stale runpy reference removed** — outdated descriptions referencing removed functionality cleaned from runpy tool docs.
- **Enter-key on session reply input** — mobile/desktop Enter-key distinction now applies to session page reply input.
- **Kanban assignee blocked on done tasks** — completed and archived Kanban tasks can no longer have their assignee changed.
- **Auto-extraction from plan markdown removed** — task auto-extraction from plan markdown removed, fixing unintended task creation.
- **Early guard for missing `file_path` in `read_file`** — prevents `AttributeError` when `read_file` is called without `file_path`.
- **Verbose lock debug removal** — `[LOCK] _llm_lock` debug logs silenced to reduce log noise.
- **Remove exa-py dependency** — unused exa-py removed from requirements.txt after exa-search skill migration.
- **Remove redundant artifacts injection** — duplicate artifacts SYSTEM.md injection removed from agents.py.
- **Replace Tailwind arbitrary classes** — arbitrary-value Tailwind classes replaced with inline CSS for predictable styling.
- **Sidebar `position:fixed`** — sidebar positioning changed to `position:fixed`, preventing flex container height issues.
- **Bypass `is_skill_enabled` in auto-assign** — `_exec_assign_skills` now bypasses the `is_skill_enabled()` gate, fixing an edge case where tools would silently fail to assign.

For the complete list of commits, see the [GitHub release](https://github.com/anvie/evonic/releases/tag/v0.7.0).



## v0.6.78 — 2026

*184 commits, 93 changes*

### New Features (13)

- **Agent Sidebar** — sidebar panel showing agent list, status, and quick access for easier agent management and switching
- **Message Wrapper Protocol** — agents automatically scan incoming messages for user preferences, facts, and instructions before responding, saving them to memory without explicit commands
- **Bubble UI Popup** — chat interface with popup bubble mode for quick interactions without full-page navigation
- **File & Image Upload** — direct file and image upload in chat with multimodal support for richer conversations
- **Audio & Video Multimodal Input** — voice and video input support in chat for richer, more natural interaction
- **Semantic Memory Conflict Detection** — intelligent detection and resolution of conflicting memories for more accurate recall across sessions
- **Auto-Inject Agent Env Vars** — environment variables automatically injected into bash/runpy tools for seamless configuration access
- **Health Endpoint** — `/health` endpoint for monitoring service availability
- **Plugin Hot Reload** — instant plugin reloads on file change without service restart, speeding up plugin development
- **Outbound File Sending** — agents can now send files to users as output artifacts, enabling richer agent-generated deliverables
- **Pre-Commit Safety Checks** — automated pre-commit validation for path safety, sensitive data scanning, and file size limits
- **Clickable Plan Badge** — plan badge in chat UI is now clickable, linking directly to the plan file for quick access
- **Skeleton Loading** — skeleton placeholder UI for smoother perceived loading during page transitions

### Plugin Features (1)

- **pinchtab_eval** — evaluate PinchTab browser automation environments with structured testing capabilities

### Enhancements (41)

- **Sticky fallback model** — fallback model now remains active until manually reset via `reset_active_model()` for more predictable behavior
- Skill management revamp with lazy/eager loading architecture
- Agent state framework with `state()` tool and namespace support for structured workflows
- `list_skillsets` + `apply_skillset` tools — browse and apply pre-configured agent templates
- `manage_skill` tool — list, enable, or disable skills at runtime
- `unassign_skill` tool — selectively remove skills from agents
- `resolve_agent_approval` tool — programmatic approval resolution for inter-agent workflows
- `llm_respond` event — standardized inter-agent text responses
- `/cwd` and `/cd` slash commands for workspace navigation from chat
- `/restart` command restricted to super agent only for safety
- `emit_event` action type for scheduler — trigger plugin events on schedule
- Session scheduler: jobs survive restart via persistence layer
- Evaluation settings UI revamp with dedicated toggle page
- Thinking bubble auto-expand on new content
- Performance: 6x caches for stats, session state, triggers, and model resolution
- Query optimizations across multiple backend paths
- UI improvements: dark mode refinements, sidebar polish, icon consistency
- Drop Python 3.9; require 3.10+
- Async agent toolbox built on top of events/triggers
- Plugin override: `default_plan_prompt` configurable per plugin
- Plugin registry event: `core.chat.chat_history_rendered`
- Truncation filters now individually configurable per tool
- `icd10_search` tool upgraded with BM25 ranking and Indonesian medical terms
- `icd10_search2` RAG search with BGE-M3 vector embeddings
- Agent detail page: hide password fields, show agent type badges, prompt length indicator
- Token stats: total vs loaded breakdown for transparency
- Runpy sandbox `http` module supports `download()` helper for binary assets
- Agent template pre-configured with eval skill for quick evaluator setup
- `find()` glob returns absolute paths matching the sandbox workspace
- Compact skill item cards on `/skills` page matching `/agents` card pattern
- API router docstring endpoint: `/api/docstring/{agent_id}`
- Sanitize commit messages before Git operations — auto-redact sensitive info
- Persistent cache for model resolution to reduce repeated DB lookups
- JWT secret auto-generated on first launch for zero-config setup
- Task text rendered as markdown in session state display
- Agent skills shown in agent list sidebar for at-a-glance awareness
- User agents always shown first in sidebar regardless of sort
- Gemma4 parser: `strip_gemma4_thinking` unified with standard parser
- Warmup: prevent thinking from being called during model warmup phase
- `user_updated` event emitted on owner name change for plugin reactivity

### Bug Fixes (38)

- **Gemma4 Bold Markdown Spacing** — fixed broken word spacing in bold text
- Kanban: gracefully handle invalid JSON in task body instead of crashing
- Scheduler: fixed next-fire-time precision and duplicate firing on restart
- Scheduler: `interval` triggers now survive process restart correctly
- Dark mode: unreadable checkbox contrast and icon visibility fixed
- XSS prevention: sanitize raw HTML in message rendering
- `@` mention auto-scroll flaky behavior on long agent lists fixed
- Memory deduplication: `remember()` no longer double-saves on retry
- Workspace root path resolution in `resolvePath()` — absolute paths handled correctly
- Agent state tool now works inside inter-agent sessions
- `send_agent_message`: agent ID allowed in `action_config` for schedule targeting
- `create_schedule`: `agent_id` defaults to caller when omitted
- `assign_tools`: tool not found returns clear error
- `assign_skills`: validates agent exists before assigning
- `sessrecap.log` truncated after plan execution — no unbounded log growth
- Gemma4 parser: double-thinking-tag extraction and hanging on large inputs fixed
- Docker-kill end_time regression in sandbox cleanup
- Thinking tag wrapper incorrectly applied to eval-only sessions
- `recall_sessions` returning duplicate summaries for inter-agent conversations
- `last_agent_id` session tracking for inter-agent switching
- Cache key collision when default model updated mid-session
- Silent agent crash on missing model config — now shows clear error
- `/agents` page crash on missing agent configs
- `bump_version.sh` not committing `VERSION` file changes
- `close` tool removed — handled internally by sandbox lifecycle
- `llm_respond` event payload for standard OpenAI-format responses
- Async event bridge error swallowing — errors now properly surfaced
- Token count regression after `truncate()` refactor
- Sandbox `get()` on localhost URLs timing out
- `read_file` tool blocking on large files from agent session
- `str_replace` returning wrong error message on ambiguous matches
- `write_file` not creating parent directories when `create_dirs=true`
- Stale `.plan` files left in repo after plan execution
- Gitignore bypass via `write_file` to `.evonic/` paths
- `read` KB tool not listing `.md` files in subdirectories
- Scheduler `max_runs` not enforced on `date` triggers
- Plugin variables not accessible in event handler callbacks

For the complete list of commits, see the [GitHub release](https://github.com/anvie/evonic/releases/tag/v0.6.78).

## v0.6.91 — 2026

*5 new features, 4 enhancements, 14 bug fixes*

### New Features (5)

- **Auto Reply-Back for Cross-Agent Conversations** — agents now automatically reply when receiving messages from other agents, enabling seamless inter-agent dialogue without manual prompting or requiring the sender to poll for responses
- **`/clear-memory` Slash Command** — new command to clear an agent's long-term memories, with full support for hyphenated command names in the slash command parser
- **`clear_all_memories` Method** — new `chat_delegation` mixin method for programmatic memory cleanup across agents, enabling automated memory management in multi-agent workflows
- **Slash Command Response Styling** — slash command responses now appear in a distinct blue style, visually separating system command output from AI-generated content in the chat
- **Missing Slash Path Hint** — when a `/_self` path is missing its leading slash, agents now provide a helpful correction hint instead of a cryptic error

### Enhancements (4)

- **Session ID in Admin List** — session IDs now visible in the sessions admin page for easier reference and debugging
- **Chat Fullscreen Persistence** — fullscreen chat state persists via `localStorage` across page reloads for a seamless user experience
- **Agent Sidebar Limit** — agent sidebar now shows a maximum of 10 entries for cleaner navigation and reduced clutter
- **Attachment Metadata** — `file_path` added to `attachment_info` metadata for richer file context in tool results

### Bug Fixes (14)

- Clear session no longer archives the session, keeping it alive for `has_session` checks
- Bold markdown regex fixed for start-of-string matching in both `llm_client.py` and `gemma4_parser.py`
- Missing-slash hints added to all four file-related tools (`write_file`, `str_replace`, `read_file`, `patch`)
- `VERSION` removed from `.gitignore` so the bump script properly commits version changes
- OGG voice messages now converted to WAV for multimodal LLM compatibility (#500)
- Missing `import os` added in `tunnel_workplace.py`
- Bubble popup now navigates to the correct session instead of always going to the agent chat room (#499)
- Sessions now auto-archive on `/clear` to prevent stale summaries in `recall_sessions`
- Mobile chat glitch resolved — SSE race condition and jQuery animation regression fixed
- Web badge display corrected in session list item UI

For the complete list of commits, see the [GitHub release](https://github.com/anvie/evonic/releases/tag/v0.6.91).

## v0.6.77 — 2026

*10 changes, 3 new contributors*

### Enhancements (3)

- **Plugin hot reload** — plugin files are now watched for changes during development. Edit your handler, plugin.json, or routes, and the plugin reloads automatically without needing `evonic plugin reload`
- **Two-pass extraction in UI** — evaluator two-pass extraction settings and results are now exposed directly in the evaluation UI for better visibility
- **Health endpoint checks** — added DB connectivity, disk usage, and Docker health checks to the `/health` endpoint for monitoring

### Bug Fixes (7)

- **Sandbox mock runner security** — `exec()` in Python mock test runner now uses AST validation to sandbox execution
- **SVG avatar XSS prevention** — avatar uploads now reject SVG files to prevent stored XSS attacks
- **Setup wizard dead TONES lookup** — removed stale TONES lookup that broke Next button on Super Agent step
- **Unreplied-chat startup scan** — limited unreplied-chat initialization scan to human-facing sessions only
- **Shallow clone git operations** — reconfigure remote to track branches for clean git fetch/pull after shallow clone install
- **.env file permissions warning** — warn about `.env` file permissions when `SECRET_KEY` is auto-generated
- **Kanban task_id type mismatch** — normalize `task_id` to string to prevent type mismatch bugs

For the complete list of commits, see the [GitHub release](https://github.com/anvie/evonic/releases/tag/v0.6.77).

## v0.5.0 — 2026

*255 commits, 110 changes*

### New Features (11)

- **Agent Artifacts** — persistent file output system with `save_artifact` tool, artifact modal viewer, `read_attachment` tool with cross-agent isolation, and attachment cleanup on session delete
- **RTK Token Compressor** — 8-stage modular compression pipeline with TOML schema, Python and Rust builtin filters, agent-specific and project-level filter overrides via KB, and token savings tracking API
- **Thinking Budget Cap** — per-model round-based budget enforcement for small model efficiency
- **Quality Monitor with Auto-Correction** — automatic correction and output parser for improved response quality
- **Long-running command guardrail** — detects build/compile commands and suggests tmux/screen alternatives
- **`/exec` slash command** — switch agent mode from plan to execute directly via chat
- **`forget_memory` tool** — long-term memory deletion for soft-deleting stale or irrelevant memories
- **`assign_skills` / `unassign_skill` super-agent tools** — assign and remove skills from agents programmatically
- **Evonic Backup System** — CLI-based backup, restore, and verification with `evonic backup` command
- **File upload in web chat UI** — upload files directly from the chat interface
- **Per-agent model fallback** — configurable fallback chain with 1 retry, persistence across sessions, and UI badge indicator

### Plugin Features (2)

- **Model-router plugin** — per-model base system prompts, model list endpoint, and token widget UI overhaul
- **Plugin widget mechanism** — auto-load `*_widget.html` in plugin detail page for custom UI

### Enhancements (53 — highlights)

- **`portal_copy` tool** — binary file transfer between workspaces and portals
- **Write-vs-Edit guard** — `write_file` now refuses to overwrite existing files, guiding agents to use `str_replace` or `patch` for surgical edits
- **Improved `patch` tool** — tiered fuzzy matching with exact, indent-tolerant, and unescape-tolerant fallback tiers
- **Dynamic edit tool suggestion** — writes overwrite guard dynamically suggests the best edit tool based on assigned tools
- **Search bars on /plugins and /skills pages** — client-side filtering for quick navigation (#362, #365)
- **Compact plugin and skill cards** — redesigned to match /agents card pattern with compact layout (#361, #364)
- **Token list SVG icons** — replaced text Edit/Delete buttons with SVG icons in API token list (#333)
- **Prompt-only skill badges** — show skills without tools as badges with divider line between Tasks and Skills
- **State API with loaded skills** — `/api/state` now exposes `loaded_skills` with skill badges rendered in sessions page (#359)
- **SSE bridge state-change trigger** — add `use_skill`/`unload_skill` to SSE state-change trigger list (#358)
- **Remove `Regular` category badge** — removed from non-system plugin cards
- **Evonet GUI improvements** — Clear button in toolbar (#343), version number in window title, FyneApp.toml for macOS metadata
- **Intent-based Skill Injection** — dynamic tool guidance by injecting relevant skill context based on agent intent
- **Process tracker** — immediate `/stop` interrupt for running tool executions via PID-based process tracking
- **Scheduler `session_prompt` action type** — trigger full LLM sessions from scheduled jobs with tool access
- **Scheduler detail modal** — display `static_message` content in scheduler detail view
- **Channel user identity injection** — inject channel user identity into agent context for personalized responses
- **Dynamic enabled-agent roster injection** — inject live list of enabled agents into super agent system prompt
- **Sanitize Docker/container language** — remove container terminology from tool descriptions for non-sandbox agents
- **Telegram username allowlist** — enhance Telegram user allowlist to include username-based filtering
- **Accurate tiktoken token counts** — compiled context now shows memories and summary with precise token counts
- **Translate remaining Indonesian to English** — all CLI commands and help text now in English (#342)

### Bug Fix Highlights (44 fixes — highlights)

- **False-positive continuation nudge** — fixed on report-style responses, completion/summary responses, and permission-seeking responses
- **Continuation nudge negation fix** — `PLANNING_RE` nudge negation broke out of loop instead of falling through
- **Safety pipeline import graceful fallback** — all tool files now wrap `safety_pipeline` import in try/except with warning log and graceful degradation
- **`_skip_safety` flag hardening** — requires strict boolean `True` to skip safety checks
- **Kanban `tool_guard` self-heal** — clears stale pending status for done/reassigned tasks
- **Dark mode UI fixes** — hover text on Advanced Settings (#352), hover styling for session items (#360), fix for user-directory plugin modals and table
- **EvoNET build fix** — fixed evonet build and `portal_copy` for absolute paths
- **`/clear` chat input fix** — clear chat input after `/clear` command submission (#392)
- **Task text sanitization** — prevent inconsistent status indicator rendering from sanitized task text
- **Loaded skill badge persistence** — clear in-memory session skill data in slash command handler (#373)
- **Fix misleading `Execution stopped by user`** — for sudo/signal deaths that were not user-initiated
- **`/help` command visibility** — fix `/help` showing `/cd` and `/cwd` commands to non-super agents
- **Fix eval page real-time logs** — escape HTML in Real-Time Logs (#335)
- **Fix session state task list display** — not shown in chat UI right panel (#226)
- **Fix portal Add button** — 6 JavaScript/HTML ID mismatches causing silent failure
- **Fix trailing newline in patch.py** — when no lines remain after patch application
- **Fix restart ready message** — proper web chat thinking bubble for slash commands
- **Show webhook secret as plain text** — instead of masked for copy-paste (#212)
- **Re-route SSE adapter after turn_split** — maintain real-time updates in monolith mode
- **Update progress persistence** — survive crashes during update with progress tracking and pre-flight checks

For the complete list of commits, see the [GitHub release](https://github.com/anvie/evonic/releases/tag/v0.5.0).

## v0.5.24 — 2026

*11 enhancements, 11 bug fixes*

### Enhancements (11)

- **Injection Guard toggle (#397)** — per-agent toggle for tool-level prompt injection detection in write_file, str_replace, patch, read_file, bash, runpy, and send_agent_message. Three response modes: block, warn, log. Configurable severity threshold. See [Injection Guard](/security/injection-guard).
- **Recall tool result contents in thinking bubble (#398)** — recall tool outputs now appear in the agent's thinking bubble for visibility
- **Auto-scroll + dark green log view (#394)** — improved Evonet and log viewing experience
- **Evonet tunnel workplace awareness** — workplace context injected into agent system prompt for Evonet-connected devices
- **`/_self/artifacts/` virtual path (#419)** — agents can now access their artifacts directory via the `/_self/artifacts/` virtual path from any execution environment
- **Plan badge clickable modal (#418)** — click the plan badge in chat to view plan details
- **Safety/Injection Guard toggles moved to Advanced Settings (#399)** — consolidated safety toggles into Advanced Settings section
- **Toast notifications + robust error parser (#395)** — improved error feedback with toast notifications
- **Model test connection visual feedback (#395)** — loading state and result feedback for model connection testing
- **Download URL/button merged** — streamlined download interface, removed curl sample hint

### Bug Fixes (11)

- UnboundLocalError on lazy skill unload
- Approval modal 409 stuck
- `.env.example` read access denied
- Summarizer JSON template crash
- SSE thinking spinner stuck
- Stale symlink false update banner
- [DONE] response content recovery
- Plan files per-agent sandbox path
- False positive `git add .gitignore`
- `str_replace` unicode escape mismatch
- Update race guard + timeout

For the complete list of commits, see the [GitHub release](https://github.com/anvie/evonic/releases/tag/v0.5.24).

## v0.3.49 — 2026

*7 commits*

### Enhancements (2)

- **Git pull --ff-only at start of update** — ensures the update process fetches the latest changes before applying updates.
- **Remove Node.js tooling** — cleaned up `package.json`, `node_modules`, and reorganized `tailwind-input.css` for a leaner project structure.

### Bug Fixes (4)

- **Sandbox toggle propagation** — fixed the sandbox enabled setting not propagating to local workplace backends (#240)
- **Dual avatar display** — removed `inline-flex` from the avatar initials fallback span to prevent duplicate avatars (#242)
- **Legacy config migration** — migrated old `~/.evonic/.env` files to the shared config directory during update (#238)
- **Local workplace file I/O** — added missing file operation methods to `LocalWorkplaceBackend` for reliable file tool usage in local workplace mode (#237)

For the complete list of commits, see the [GitHub release](https://github.com/anvie/evonic/releases/tag/v0.3.49).

## v0.3.43 — 2026

*24 commits*

### Enhancements (9)

- **Auto-refresh on workspace save** — the Web UI auto-refreshes after saving a valid workspace directory path in agent settings (#232)
- **Pre-compiled CSS** — migrated from Tailwind Play CDN to a pre-compiled CSS build for faster page loads and offline reliability (#235)
- **CSS reset cleanup** — removed redundant CSS reset in `style.css` as part of the CSS migration (#235 follow-up)
- **Session list dividers** — added visual dividers between session list items in the chat room sidebar for better readability (#236)
- **Divider border styling** — `!important` flag added to divider borders for consistent rendering (#236)
- **Lazy badge repositioned** — the "lazy" badge now appears to the right of the skill name in skill cards for better alignment (#230)
- **CLI refactoring** — deduplicated `EVONIC_BANNER` by importing it from `cli.commands` across all CLI modules
- **ASCII art update** — refreshed the Evonic banner ASCII art
- **Docs update** — AgentAPI README updated with session behavior clarification

### Plugin Features (1)

- **AgentAPI stateless sessions** — Agent API requests are now stateless by default. Use the `X-Session-Id` header to opt into stateful sessions with conversation history (AgentAPI plugin)

### Bug Fixes (9)

- **Orphaned tool messages** — dropped orphaned and duplicate tool messages from reconstructed conversation context
- **JSONL rebuild guard** — prevented JSONL history rebuild when prefetch cache is in use
- **Semantic message counting** — fixed JSONL tail scan to count semantic messages, not raw entries
- **Lazy skill authorization** — `assigned_tool_ids` is now properly updated on skill load, unload, and restore
- **AgentAPI message handling** — system messages sent via AgentAPI are now correctly treated as user messages
- **Synthetic tool responses** — injected synthetic tool responses for interrupted tool calls in conversation history
- **Tool authorization guard** — `real_executor` now blocks unassigned tools with an authorization guard
- **Prompt date format** — fixed `current_datetime` in `DEFAULT_SUMMARIZE_PROMPT` to use single braces (#277)
- **Stale shell helpers** — removed stale `evonic` shell helper references from the codebase (#229)

For the complete list of commits, see the [GitHub release](https://github.com/anvie/evonic/releases/tag/v0.3.43).

## v0.3.19 — 2026

*113 commits*

### New Features (2)

- **Portal feature** — virtual path mapping for agent file I/O, enabling external filesystem access through agent tools under the `/_portal/` prefix
- **recall_sessions built-in tool** — query session summaries from the database with keyword search

### Plugin Features (2)

- **Webhook input filter** — per-event-type JSON filter configuration for webhook payloads (GitHub Webhook plugin)
- **AgentAPI token management UI** — create, edit, delete, and inspect API tokens for agent access (AgentAPI plugin)

### Enhancements (13)

- **Session State** — mode/plan_file/tasks migrated from Agent State to dedicated Session State with mode badge and task/plan file display
- **Skill briefs and lazy/eager guard** — skill descriptions with load behavior control and visual badges
- **Lazy badge on skill cards** — visually indicate which skills use lazy tool loading
- **Stale sandbox cleaner** — robust cleanup of orphaned containers with `clear-sandbox` CLI command
- **Sandbox awareness injection** — inject sandbox environment notice into agent system prompt
- **Show skill ID in skills page** — display skill identifier alongside name
- **Render task text as markdown** — in Session State panel for rich formatting
- **Update navbar logo** — use `mascot.png` for improved branding
- **Structured logging** — agent messaging tool inclusion in agent log routes
- **Add LICENSE (AGPL-3.0) and COMMERCIAL.md** — clear licensing with commercial terms
- **Simplify sandbox naming** — use `evonic-<session-id>` pattern
- **Plugin export/import (.evop)** — package and distribute plugins as portable archive files
- **Push notification system** — proactive push notifications to users via scheduler with period/channel configuration

### Bug Fix Highlights (28)

- **Security audit fixes** — resolved C-1, C-2, M-4, M-6, M-7, H-5 findings from production readiness audit
- **.env file protection** — extended to all file operation tools (`patch`, `str_replace`) with path normalization
- **Path traversal prevention** — skill installation now blocks directory escape attempts
- **Command injection prevention** — update manager sanitizes version strings
- **Date/time injection** — current date/time injected into summarization prompt to prevent LLM date hallucination
- **Session continuity** — unsummarized assistant context preserved in conversation tail
- **Infinite loop fix** — missing nudge counter increment in empty PLANNING_RE resolved
- **Mobile persistence** — web chat state survives page navigations on mobile
- **Dark mode fixes** — agent state UI text and evaluation conversation blocks now render properly in dark theme
- **Sub-agent replies** — forwarded to correct parent agent session
- **Slash command interception** — fixed for `send_as_user` and scheduler routing

For the complete list of commits, see the [GitHub repository](https://github.com/anvie/evonic).

