---
title: Google Antigravity
description: Use the signed-in agy CLI as a chat model and an image generator — no API key, with Evonic still in charge of every action.
---

**Google Antigravity** is a provider that drives the official `agy` command. You sign in once with Google, and Evonic uses that session to run chat turns and to generate images — no API key, no separate billing setup.

Think of it as a sibling of the [Claude Code CLI provider](/system/models#claude-cli-subscription-provider): Evonic spawns the CLI in print mode for each request and treats it as a plain language model. The tool behind the API format is `agy_cli`.

:::note[New in v1.9.0]
The Antigravity provider, its image support, and the `antigravity` image-generation provider all arrived in v1.9.0.
:::

## Why it exists

If you already pay for Antigravity through Google, you should not need a second, token-priced API key to use those models in Evonic. This provider reuses the login you already have — while keeping Evonic's own tools, workplaces and safety checks in charge of what the agent actually does.

## Requirements

Before you start, check these:

| Requirement | Why |
|---|---|
| The `agy` binary on the server's `PATH` | Evonic runs it directly. If it is missing, the provider reports **Antigravity CLI not found. Install it, then run `agy` to sign in.** |
| A signed-in `agy` session | Model listing and turns need a Google login. A provider that is not signed in returns **Not logged in. Run `agy` in a terminal and sign in.** |
| A terminal on the Evonic host (once) | The sign-in happens in `agy`, not in the browser UI. |

## Step 1 — Sign in once

On the machine that runs Evonic, open a terminal and run:

```bash
agy
```

Complete the Google sign-in in the browser window it opens. That is the only time you touch the login: **Evonic never reads, copies, refreshes or stores your Google credentials.** It only spawns `agy` in print mode.

You can confirm the session at any time from the provider card's **Check again** button, or from the command line:

```bash
agy usage --output-format json
```

A successful answer reports `"status": "SUCCESS"`.

## Step 2 — Add the provider

1. Go to **System › Models** and click **Add Provider**.
2. Set **API Format** to **Antigravity (agy CLI)**.
3. Save. No base URL and no API key are needed.
4. Open the provider's auth panel and click **Check again**. It should read *Antigravity CLI &lt;version&gt; signed in*.

## Step 3 — Add a model

1. On the same page, click **Add Model** and pick the Antigravity provider.
2. Choose a model from the list. The list comes from `agy models`, with the effort suffix folded away — `agy` lists one entry per effort level (`gemini-x-low`, `gemini-x-high`), and Evonic picks the level from the model's thinking budget instead.
3. Save, then assign the model to an agent like any other chat model.

**That is the whole setup.** From here the model behaves like any other: it answers chat, calls tools, and appears in model pickers and chains.

## What actually happens on a turn

This matters because `agy -p` runs shell commands and writes files on the host **by default**. Two layers stop that:

1. **A throwaway agent with an empty tool list.** Each call builds a temporary custom agent whose only native tool is `finish`. The saved conversation is deleted afterwards.
2. **Session-only deny rules.** The call is started with `--settings` carrying a `permissions.deny` list — `command(*)`, `write_file(*)`, `read_url(*)`, `mcp(*)` and `read_file(*)`.

Your tools are then **emulated through `--json-schema`**: the model is asked to reply with `text` plus a list of `{name, arguments_json}` tool calls. Evonic executes each one through its normal agent loop. So a `bash` call requested by an Antigravity model goes through the same safety pipeline, the same workplace and the same sandbox as any other model's call.

One consequence worth knowing: **the reply is a structured `finish` payload**, not free prose. The provider asks the model to deliver everything — including a plain chat answer — inside `finish`, so text written outside it is discarded.

## How pictures are handled

`agy` takes only text as input and sees an image through its own `view_file` tool. So a call that carries pictures is the one exception to the lockdown, and it is confined three ways:

- **A `PreToolUse` hook** allows only `read_file`/`view_file` on a path inside the picture folder Evonic just wrote, plus `finish`. Anything else is denied.
- **Deny rules** cover the places secrets live — your home directory, the project root, `/etc`, `/home`, `/root`, `/Volumes`, `/proc`, `/sys`, `/opt`, `/srv`, `/var/lib`, `/var/log`, `/var/www` and similar.
- **A check after the fact** discards the reply if the CLI reported reading anything other than the pictures.

Calls **without** pictures stay fully locked down and never get the file viewer.

:::caution[No native vision outside the picture folder]
A vision call can only look at the images you attached (up to four per turn). It cannot open other files. If an agent needs to look at a file that is not an attachment, have it read the file through Evonic's tools and pass the text to the model instead.
:::

## Image generation

The `agy` CLI can also generate images through its `generate_image` tool, and Evonic exposes that as the **Antigravity** provider of the [`image-generator` skill](/skills/skills#installing-skills).

Key points:

- **No API key.** Images count against the quota of the signed-in Google account.
- **Off by default.** Turn on **Enabled** in the skill's Antigravity section.
- **One image per request**, with sizes mapped to aspect ratios — `1024x1024` and `768x768` become `1:1`, `1344x768` becomes `16:9`, and so on.
- **Time limit** defaults to 180 seconds (allowed range 30–600).
- **Locked-down arguments.** `PreToolUse` allows only `Prompt`, `ImageName` and `AspectRatio`, and records every approval. An image without a recorded approval is discarded — `generate_image` can also read local files through `ImagePaths`, even with `read_file` denied, and the CLI does not report that argument.
- **Cleanup.** The per-call folder under `agy`'s brain directory is deleted afterwards, because `agy` otherwise leaves the full transcript behind.

**Example — a quick image from chat:**

```text
Generate a 1024x1024 watercolour icon of a lighthouse at dusk.
```

If Antigravity is the default provider and it is enabled, the agent calls `image-generator`'s `generate_image`, and the result lands in the agent's artifacts.

## Choosing models and effort

- **Models** come from `agy models`. A model that does not appear there cannot be used.
- **Effort** follows the model's thinking setting: Evonic passes `--effort` with `low`, `medium`, `high` or `xhigh` (`max` is sent as `xhigh`). You do not pick a `-low`/`-high` variant by name — you set [Reasoning Effort](/system/models#reasoning-effort) and Evonic maps it.

## Limits and caveats

| Limit | What it means in practice |
|---|---|
| **One process per turn** | Each turn is a fresh `agy` process, so there is no cross-turn state inside the CLI. Memory lives in Evonic's session, not in `agy`. |
| **Default timeout of 300 seconds** | A slow turn is cut off rather than left hanging. |
| **Pictures only up to four per turn** | More attachments than that are not all shown. |
| **No native vision outside the picture folder** | See the caution above. |
| **Requires `agy` on `PATH`** | A container or a new host needs the CLI installed before the provider works. |
| **Cannot choose an image model** | Antigravity image generation decides the model itself; asking for one returns an error. |

## Troubleshooting

| Symptom | What to do |
|---|---|
| **Antigravity CLI not found** | Install `agy` on the Evonic host and make sure the server's `PATH` includes it. |
| **Not logged in** | Run `agy` in a terminal on that host and sign in. Then press **Check again** on the provider. |
| **No models in the list** | Run `agy models` in a terminal. An empty list usually means the login expired. |
| **An image request fails with "not installed or not signed in"** | The image path uses the same CLI session — re-check the sign-in. |
| **A turn ends with a bare acknowledgement** | The model answered before `finish`; Evonic keeps a reply written before the forced `finish` rather than the acknowledgement, so re-run the turn if the answer still looks empty. |

## Related

- [Models](/system/models) — providers, chains and API formats
- [Video Generator](/skills/video-generator) — the other media skill, with its own providers and queues
- [Claude Code CLI](/system/models#claude-cli-subscription-provider) — the same "CLI as a model" pattern
- [Safety](/security/heuristic-code-safety) — what happens to every tool call
