---
title: Models
description: "Model configuration: managing LLM models for agents."
sidebar:
  order: 5
---

Models define the language models that power agent conversations. Evonic supports multiple model providers and local inference engines.

## Supported Runners

| Runner | Best For | Hardware Requirements |
|--------|----------|----------------------|
| [Ollama](/local-models/ollama/) | Quick setup, multi-model support | Moderate (CPU/GPU) |
| [llama.cpp](/local-models/llama-cpp/) | Maximum portability, edge devices | Low to Moderate |
| [vLLM](/local-models/vllm/) | High-throughput production workloads | High (GPU recommended) |

## Model Configuration

Models are managed via:

- **CLI**: `evonic model list`, `evonic model add`, `evonic model rm`
- **API**: REST endpoints for programmatic management
- **Web UI**: Manage models from the Models page (`/system/models`)

Each model has a provider (e.g., `openai`, `anthropic`, `llama.cpp`), a base URL, API key, and configuration options like max tokens, timeout, and temperature.

## Main-Plus-Fallback Model Chains

*Introduced in v1.8.0. Replaces the single "default fallback model" setting.*

A chain is one main model plus up to **five** fallback models, tried in order when the one before it fails. Evonic keeps three chains:

| Chain | Who uses it | Where to edit it |
|---|---|---|
| **Default model & fallbacks** | Every agent and evaluation with no model of its own, `LLMClient` default callers, and the Kanban enhancer | **System › General › Models & Routing** |
| **Vision models** | `describe_image` and `describe_video`, when no per-agent vision model is set | **System › General › Models & Routing** |
| **KB Organizer model & fallbacks** | The background KB Organizer sub-agent | **System › General › Models & Routing** |

The runtime walks a chain top to bottom. A model that has since been disabled, deleted, or (for vision) does not support images is skipped rather than cutting the chain short, so one stale slot does not take the rest with it.

:::note[Chains are the default, not a rule]
An agent with its own chain keeps using it. The global chain applies when the agent has no model of its own — and for background callers that were never wired to an agent, like the Kanban enhancer.
:::

### Per-agent chains

*Changed in v1.9.0.*

An agent used to have a model plus **one** fallback. Agent settings → **Model & Environment** now shows the same main-plus-fallbacks card as System settings: one main model and up to **five** ordered fallbacks.

- **The order is the point.** The runtime walks the chain top to bottom and stops at the first model that answers. A model that has since been deleted or disabled is skipped, not fatal.
- **When every model fails**, the turn fails with the provider error from the last attempt. There is no silent switch to the global default once an agent has its own main model.
- **An empty main model means “follow the default”.** The agent then uses the global default model and its global chain, so one edit at System level moves every such agent.
- **An explorer with `inherit_parent_model` copies the whole chain**, not just the first entry, so a sub-agent behaves like its parent even when the parent's chain changes later.
- **Export and import carry the chain**, and deleting a model warns you about references held deeper in a chain — not only the first slot.

**Where it lives:** the chain is stored as JSON in `agents.fallback_model_ids`, and the first entry is mirrored into `fallback_model_id` so older readers keep working. Through the API, `GET`/`POST /api/agents/<id>/model` read and write `fallback_model_ids`; the legacy `fallback_model_id` still works and becomes a one-model chain.

**Example:** an agent whose local model is the primary, with two online fallbacks:

| Slot | Model |
|---|---|
| Main | `local-qwen3-32b` |
| Fallback 1 | `deepseek-chat` |
| Fallback 2 | `gpt-4o-mini` |

If the local GPU host is rebooting, that agent keeps answering on `deepseek-chat` while every *other* agent is unaffected — because this chain belongs to the agent, not to the installation.

### Editing a chain

1. Open **System › General › Models & Routing**.
2. Find **Default model & fallbacks** (or **Vision models**, or **KB Organizer**).
3. Click **Manage** to open the picker.
4. Pick the models you want on the left; they appear in order on the right. The first one is the main model, the rest are fallbacks.
5. Reorder with the arrows or by dragging, remove what you do not want, then save.

The card shows the main model on top and the fallbacks as numbered pills below it, with an `n/max` count next to **If it fails**. Hovering a pill turns its number into a remove button, which saves immediately — if that save fails, the card comes back with an error beside **Manage**.

**A concrete example:** you run a local model as your default because it is free, and you want to stay online when your GPU host is rebooting.

| Slot | Model |
|---|---|
| Main | `local-qwen3-32b` |
| Fallback 1 | `deepseek-chat` |
| Fallback 2 | `gpt-4o-mini` |

When the local model is unreachable, Evonic tries `deepseek-chat`, then `gpt-4o-mini`, and only reports an error when all three fail. Without the chain, every agent on the default would fail at the same moment.

### How chains are stored

A chain is a JSON list, for example:

```json
["local-qwen3-32b", "deepseek-chat", "gpt-4o-mini"]
```

Behind it, the older single-model settings still exist and mirror the first entries — `default_model_fallback_id`, `vision_fallback_model_id` and `vision_fallback_model_2_id`. That cuts both ways:

- **Writing** a chain updates those old keys, so an older reader or plugin still sees the first fallback.
- **Reading** an installation that predates the list returns the legacy keys as a chain. No migration step is needed.

Blank entries and duplicates are dropped and the list is capped at five. The chain keys themselves are `default_model_fallback_ids`, `vision_fallback_model_ids` and `kb_organizer_fallback_model_ids`.

### The picker and skill variables

The same picker component is used anywhere a chain is edited, including skill settings. A skill can declare a variable of type `model_chain` (one main model plus fallbacks) or `model_list` (a plain list of models), and the Explorer skill uses both for its own saving and fallback behaviour. That means a skill gets the same search, ordering and removal experience as the core settings — no free-text model IDs.

### One reliability note

The LLM client also caps runaway reasoning and retries a `generation_timeout` with half the output budget and thinking turned off, so a single over-long generation does not end a turn that a shorter retry would have completed.

## Model Types: LLM or Decision

*Introduced in v1.6.0.*

Every model has a **Type**:

| Type | What it is for | Where it appears |
|---|---|---|
| **LLM** | Chat. Normal conversation, tool use, sub-agents, everything an agent does. | Agent model pickers, the chat model switcher, the global default model |
| **Decision** | Structured decisions for Decision Profiles and [DMSS](/security/dmss). | Only Decision Profiles and the DMSS model picker |

A model is one or the other — never both.

:::note[Replaces two older fields]
The **Type** field replaces the descriptive Remote/Local field and the separate "Decision Models capability" checkbox. If you are looking for "Local" and "Remote", that information now lives in the provider, not the model.
:::

Decision models are hidden from agent and chat model pickers, so you can't accidentally chat with a model that only answers structured decision schemas. A decision model also cannot be the global default chat model.

### What happens on upgrade

Upgrading to v1.6.0 rewrites model types once:

- A model that advertised decision support becomes a **Decision** model.
- If agents also used that same model for chat, it stays an **LLM**, and a **decision copy** takes over its Decision Profile references — so profiles keep working and chat keeps working.
- Older rows that stored `remote` or `local` in the type column are read as **LLM**.

Nothing needs to be re-created by hand. Open **System › Models** after upgrading to see the resulting types.

### Creating a decision model

1. Go to **System › Models** and add a model as usual.
2. Set **Type** to **Decision**.
3. Point it at a provider that supports the decision protocol (SystemOne, or the built-in LiquidAI d1-3B model).
4. Save, then select it in a Decision Profile or in [DMSS](/security/dmss).

**Example:** keep `kimi-k2` as an **LLM** for agent chat, and add the built-in LiquidAI d1-3B model as a **Decision** model for command safety. Both can live in the same installation.

## Reasoning Effort

*Introduced in v1.7.0.*

Some OpenAI-compatible providers — DeepSeek is the common one — accept a `reasoning_effort` hint that tells the model how hard to think before answering. Evonic can send it **per model** and **per agent**.

### Setting it on a model

1. Open **System › Models** and create or edit a model.
2. Find **Reasoning Effort** and pick a value.
3. Save.

| Value | Effect |
|-------|--------|
| **Provider default** (empty) | The key is omitted from the request entirely, so the provider applies its own default |
| `low` | Least thinking, fastest |
| `medium` | Balanced |
| `high` | More thinking |
| `max` | Most thinking — slowest, highest token use |

The value is stored lowercase and matched case-insensitively, so `HIGH`, `High` and `high` are the same thing. An invalid value is rejected rather than stored.

### Overriding it per agent

*Also new in v1.7.0: you do not need to clone the model row.*

Open the agent's **General** tab and set **Reasoning Effort** next to its model. Leave it on **Inherit from model** to use the model's value.

**Example:** you have one `deepseek-reasoner` model set to `high`. Most agents should use it unchanged, but one heavy research agent should think harder and one chatty agent should be cheap. Set the research agent to `max` and the chatty one to `low` — the model row stays untouched, so every other agent keeps `high`.

### Precedence

The value actually sent with a request is resolved in this order:

1. **Agent override**, if set
2. **Model value**, if set
3. **Nothing** — the key is absent and the provider decides

An empty string or `null` clears an override, which is why "Inherit from model" works. The setting travels with the agent through **clone**, **export** and **import**, so a shared agent behaves the same way on another installation.

:::note
`reasoning_effort` is only forwarded to OpenAI-compatible providers. Anthropic-format and Claude CLI models ignore it.
:::

## Testing a Connection

*The decision-model test is new in v1.7.0.*

Every model card has an **endpoint ping** that sends a short prompt and reports whether the model answers, with latency. Decision models are different — they cannot be pinged with a chat prompt — so their card and the model form gained their own **test button**.

A decision-model test:

- Uses the model's provider endpoint and credentials.
- Accepts an optional `base_url` override, so a connection override can be tested **before** you save it.
- Works for a native SystemOne decision model, which previously failed the test outright.

The result is a short message with rounded latency. The full probe output stays inside the connection-test modal — it is not printed in a toast, because the summary names the resolved endpoint.

## Model Management

*Redesigned in v1.5.6.*

The Models page (`/system/models`) now presents each model as a **card** with a few quality-of-life additions:

- **Endpoint ping** — each model card has a one-click ping (bolt icon) that sends a short prompt through the model and reports whether it answers, with latency. A quick way to check that a provider endpoint is actually reachable before you rely on it.
- **Provider deletion** — delete a provider together with all of its models. You see an impact preview (which models will be deleted) before confirming, and deletion is blocked while the provider still holds the global default model.
- **AI brand marks** — the model switcher and the Models page show provider brand marks (Claude, OpenAI, Gemini, DeepSeek, Qwen, Mistral, Meta, Grok, and more), so you can tell at a glance which model you're talking to.
- **Click to edit** *(v1.6.0)* — clicking a model card opens its edit dialog directly, so you no longer have to hunt for the edit button.

### Per-Session Model Switching

You can switch the model for a single chat session without touching the agent's configuration:

1. Open the **state panel** in the chat (right side).
2. Click the **Model** row — a dialog opens with a searchable list of your enabled models, each with its brand mark.
3. Pick a model.

The choice is stored on the **session only**. The agent's primary and fallback models (Agent settings → Model & Environment) are never touched, so you can try a different model in one conversation and fall back to the default when the session ends.

**Example:**

You're chatting with an agent that uses `gpt-4o` by default, but you want to test how `claude-sonnet` handles the next question. Click the Model row in the state panel, pick `claude-sonnet`, and continue the conversation — no agent settings changes, no restart.

## Export and Import Model Configuration

*Introduced in v1.8.0.*

Setting up a second Evonic instance used to mean retyping every model and provider. Now a model setup travels as a JSON file.

### Export

**From the UI:** open **System › Models**, click a model card to edit it, then click **Export** in the modal footer. The browser downloads that one model. To export everything, use the API below — the modal exports the model you opened.

**From the API:**

```http
GET /api/models/export
GET /api/models/export?id=<model-id>
```

Repeat `?id=` to export several specific models. With no `id`, every model is included. The download is named `evonic-models-YYYYMMDD.json`, or `evonic-model-<id>-YYYYMMDD.json` for a single model.

A file looks like this:

```json
{
  "format": "evonic-models/v1",
  "exported_at": "2026-11-27T04:30:00+00:00",
  "providers": [
    { "id": "deepseek", "name": "DeepSeek", "type": "remote",
      "adapter_key": null, "api_format": "openai", "enabled": true,
      "base_url": "https://api.deepseek.com" }
  ],
  "models": [
    { "id": "deepseek-chat", "name": "DeepSeek Chat", "type": "llm",
      "provider": "deepseek", "model_name": "deepseek-chat",
      "max_tokens": 32768, "timeout": 60, "thinking": false,
      "enabled": true, "is_default": false }
  ]
}
```

See the [Models API](/reference/api-models) for every field.

### What the file never carries

The export is built to be safe to share:

- **No credentials** — no `api_key`, no OAuth tokens, no provider connection options. Those are free-form and could hold a secret.
- **No secret-bearing URLs** — an endpoint with a username, password, query string or fragment is dropped rather than exported.
- **No default choice** — `is_default` is always `false`. Which model is the default is each installation's own decision.
- **Only the providers you need** — a provider is included only when one of the exported models uses it.

Credentials are added again on the importing instance, once.

### Import

**From the UI:** open **System › Models**, click **Add Model**, then **Config from file** at the bottom of the modal. Pick the JSON file. Evonic validates it first and shows a summary — how many models and providers it will create, what already exists, and what cannot be imported — and only then applies it.

**From the API**, with a dry run first:

```json
{
  "data": { "format": "evonic-models/v1", "providers": [], "models": [] },
  "dry_run": true
}
```

`POST /api/models/import` with that body reports the plan without changing anything. Send the same body without `dry_run` (or with `false`) to apply it.

The import follows a few firm rules:

| Situation | What happens |
|---|---|
| A model ID already exists here | Skipped — the existing model is never overwritten |
| A provider already exists here | Reused untouched, credentials and all |
| A provider is missing | Created without credentials, so you can add the key afterwards |
| A model in the file is invalid | Reported by ID with the reason; the valid models still import |
| The file says a model is the default | Ignored — the import never changes your default |
| Too many entries | Refused: at most 100 providers and 500 models per file |

The response reports three lists each for providers and models (`create`, `existing` or `skipped`, and `errors`), plus `needs_credentials` naming any provider you must finish configuring.

:::tip[Test a file without importing it]
`dry_run` is what the UI uses before it asks you to confirm. It is also the safest way to check a colleague's export before it touches your models.
:::

## API Format Translation

*Introduced in v0.7.0.*

The LLM client now supports translating between **OpenAI** and **Anthropic API formats**, configurable per-model via an **API Format** dropdown in the model modal.

| Format | Description |
|--------|-------------|
| **OpenAI** | Standard chat completions format (default for most providers) |
| **Anthropic** | Anthropic's native Messages API format |
| **Claude CLI** | Drives the official `claude` CLI in print mode — use a Claude subscription (Pro/Max) without an API key (v1.5.0) |
| **Antigravity (agy CLI)** | Drives the official `agy` CLI in print mode — use a signed-in Google Antigravity account without an API key (v1.9.0) |

### How It Works

When you set a model's API format to **Anthropic**, the LLM client:

1. Takes the internal OpenAI-format request (messages, tools, system prompt)
2. Translates it to Anthropic's Messages API format
3. Sends the translated request to the model's base URL
4. Translates the Anthropic-format response back to the internal format

This means you can connect **Claude and other Anthropic-compatible models natively** without a proxy. Just set the base URL to an Anthropic-compatible endpoint and switch the API format to Anthropic.

### Configuration

1. Go to **System → Models** (`/system/models`)
2. Create a new model or edit an existing one
3. Find the **API Format** dropdown in the model form
4. Select **Anthropic** for Anthropic-compatible models
5. Configure the provider, base URL, and API key as usual

The format is set **per-model**, so you can mix OpenAI-format and Anthropic-format models in the same deployment.

## Claude CLI Subscription Provider

*Introduced in v1.5.0.*

The **Claude CLI** API format lets you use an existing Claude subscription (Pro/Max) through the official `claude` CLI — no Anthropic API key required. Evonic spawns the CLI in print mode for each request, and the Claude Code client talks to Anthropic directly.

**How it works:**

1. Install the official `claude` CLI on the machine running Evonic (it must be on the server's `PATH`).
2. Log in once with `claude auth login` and complete the subscription sign-in.
3. Create a model in **System → Models** and set its API format to **Claude CLI**.

**What to know:**

- **Your tokens stay yours** — Evonic never reads, copies, or refreshes the CLI's OAuth tokens.
- **Plain LLM mode** — the CLI's built-in tools, settings, MCP servers, and session persistence are disabled, so Evonic's own tools, workplaces, and safety checks stay in charge of every action.
- **Native image input** — images sent to a Claude CLI model are passed through as native Claude image blocks (no base64 workaround needed).
- **Model choices** — the CLI's available Claude models are offered in the model form.

### Configuration

1. Go to **System → Models** (`/system/models`)
2. Create a new model (or edit an existing one)
3. Set **API Format** to **Claude CLI**
4. Pick a Claude model and save — no base URL or API key needed

## Google Antigravity (`agy` CLI) Provider

*Introduced in v1.9.0.*

The **Antigravity (agy CLI)** API format works the same way as Claude CLI, but for Google Antigravity: Evonic runs the official `agy` command in print mode and uses the Google account that `agy` is signed in with.

**What to know:**

- **No API key, and no stored login** — Evonic never reads or copies the Google credentials. Sign in once by running `agy` in a terminal on the Evonic host.
- **Plain LLM mode** — the CLI's shell and file tools are denied for these calls, so Evonic's tools, workplaces and safety checks stay in charge. Tool use is emulated through `--json-schema`.
- **Not connected? You are told.** A provider without a signed-in `agy` returns *Not logged in. Run `agy` in a terminal and sign in*, and one without the binary at all returns *Antigravity CLI not found*.
- **Model choices** — the model form lists what `agy models` reports, with the effort suffix folded away.
- **Pictures** — up to four attachments per turn are shown through `agy`'s file viewer, confined to the picture folder. There is no native vision outside that folder.
- **Images too** — the same CLI can generate images through the `image-generator` skill, with no API key and off by default.

For the full walkthrough — sign-in, limits, tool emulation and image generation — see [Google Antigravity](/proprietary-models/google-antigravity).

## Duplicating a Model

*Introduced in v0.2.6.*

Instead of creating a new model from scratch, you can **duplicate an existing model** and tweak its settings. This is useful when you want to:

- Create a variant of a model with different parameters (e.g., higher temperature)
- Set up the same model with a different API key or base URL
- Copy a model from one provider setup to another

### Via Web UI

1. Go to **System → Models** (`/system/models`)
2. Find the model you want to duplicate
3. Click the **Duplicate** button (copy icon)
4. A new model form opens pre-filled with the original's settings
5. Adjust the settings as needed (name, provider, parameters, etc.)
6. Click **Save**

### Via CLI

```bash
evonic model clone <source_model_id> --id <new_model_id> [--name "New Name"]
```

**Example:**

```bash
evonic model clone gpt-4 --id gpt-4-hightemp --name "GPT-4 High Temp" --temperature 0.9
```

This clones the `gpt-4` model configuration and creates a new model called `gpt-4-hightemp` with a higher temperature setting.

### Cloning vs Creating

| Aspect | Clone | Create from scratch |
|--------|-------|-------------------|
| Time | Instant — all fields pre-filled | Manual entry of every field |
| Error-prone | Low — settings are copied | High — easy to mistype config |
| Use case | Tweaking parameters | Adding completely new providers |

## New Model Providers

*Introduced in v0.2.0.*

Evonic supports the following additional model providers beyond the standard OpenAI-compatible endpoints:

| Provider | Description | Configuration |
|----------|-------------|---------------|
| **OpenCode Zen** | Optimized for code generation and analysis | Set `provider` to `opencode-zen` in model config |
| **OpenCode Go** | Lightweight code-focused model for edge devices | Set `provider` to `opencode-go` in model config |
| **Ollama Cloud** | Cloud-hosted Ollama models for remote inference | Set `provider` to `ollama-cloud` with your API key |

These providers follow the same configuration structure as other models but may have provider-specific parameters available in the Advanced Settings section.

## Learn More

- [Local Models Overview](/local-models/overview): why local-first and model selection
- [Ollama](/local-models/ollama/): setup and configuration
- [llama.cpp](/local-models/llama-cpp/): setup and configuration
- [vLLM](/local-models/vllm/): setup and configuration
- [Model Selection](/local-models/model-selection/)
- [Quantization](/local-models/quantization/)

