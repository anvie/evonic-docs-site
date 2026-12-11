---
title: Native Decision Model
description: Evonic's built-in decision model feature — Decision Profiles, the Bounded Playground, and integrating decisions into skills and plugins.
sidebar:
  order: 6
---

# Native Decision Model

We call it the **Native Decision Model**. The best part? You don't need to install anything extra or wire up a separate service. Evonic supports decision models natively — you can just start using it.

A decision model is a model that answers structured, yes-or-no-or-review questions: *"Should this command run?"*, *"Does this text match the pattern?"*, *"What category does this belong to?"* — and it does it fast, consistently, and with a confidence score.

## Decision Profiles

To make decision models easy to reuse, Evonic wraps them in something we call a **Decision Profile**.

A decision profile is a **named, versioned bundle** that ties together:

- A **decision type** (what question you're answering)
- A **schema** (the shape of the answer the model should return)
- A **primary model** (the decision model that will answer)
- **Fallback behavior** (what happens if the model is slow, down, or unsure)

Profiles are created, edited, and validated from the administration UI before they go live. This means you can tweak a profile, test it, and version it — without touching any code.

### A concrete example

Imagine you want an agent to route incoming messages into categories like *"billing"*, *"technical"*, or *"general"*. Instead of writing routing logic in Python, you:

1. Define a decision type: `message_category`
2. Write a schema that asks the model to return one of those categories plus a confidence score
3. Point the profile at a decision model (like the built-in LiquidAI d1-3B)
4. Add fallback models for when it is down, or leave the model empty to run on the global default chain

Now any skill or plugin can ask *"what category is this message?"* using the profile name — no model details, no schema parsing, no provider URLs.

## Fallback Chains

*Introduced in v1.8.0.*

A decision profile used to hold one model and one fallback. It now holds a **main model plus up to five fallbacks**, tried in order, which matters when a small local classifier restarts or a provider rate-limits you.

### How a profile tries its models

- The main model is tried first, then each fallback in the order you set.
- A longer chain may raise the number of attempts so every model gets one try — but the profile's **`retry_limit`** still bounds the total. A chain is not an unlimited retry loop.
- If the profile has **no model of its own**, it runs on the **global default decision chain**. That chain is edited in **System › General › Models & Routing**, directly above **Task Classifier**.
- The profile timeout is a budget for the whole decision, not a fresh timeout per model. A slow first model leaves less time for the rest.

### Where the chain is stored

The ordered list lives in `fallback_model_ids_json`. The first entry is mirrored to `fallback_model_id`, so older rows and callers that only know about one fallback keep working: a profile written before chains existed reads as a one-model chain, and an update that sends only `fallback_model_id` replaces the chain with that single model.

In the API and the UI you work with the list, `fallback_model_ids`.

### Editing it

In the administration UI, open the profile and use the same model-chain card as the chat models: pick the main model, then add fallbacks in order. **Only decision models can be picked**, and the main model and its fallbacks must all be different.

Programmatic example — update the model part of an existing profile:

```http
PUT /api/admin/decision-profiles/message_category
```

```json
{
  "primary_model_id": "liquidai-d1-3b",
  "fallback_model_ids": ["d1-3b-alt", "d1-3b-local"],
  "retry_limit": 2
}
```

With `retry_limit: 2` the runtime makes at most three attempts, and the main model plus two fallbacks fit exactly.

To set the global default chain that model-less profiles use:

```http
PUT /api/admin/decision-default-models
```

```json
{ "model_ids": ["liquidai-d1-3b", "d1-3b-local"] }
```

The first entry is the main model.

### Per-call overrides

Server code asking through `ask()` or `notify_agent()` can pass `override_fallback_model_ids` next to `override_model_id`. The override is stored on the session as `model_override_fallback_ids`, and the LLM loop tries those models in order when the overridden model fails. The KB organizer uses the same mechanism with its own chain, `kb_organizer_fallback_model_ids`, which you edit under **System › General › Models & Routing**.

An override never changes the agent's configuration or the profile — it applies to the turn it was passed to.

## Testing in the Bounded Playground

Before you wire a profile into production, you can test it in the **Bounded Playground**.

It's a safe, inference-only space where you feed sample payloads to a profile and see how it responds. The key thing to know: **playground runs never touch production activity or state**. You can experiment freely, break things, and delete samples — all without risking your real data.

**Example workflow:**

- Create a profile for `message_category`.
- Open the Playground and send a few sample messages.
- Check the returned category and confidence score.
- If confidence is too low, adjust the schema or the model, then test again.

Once you're happy, the profile is ready to ship.

*Changed in v1.9.0:* the playground now resolves the **global default decision models** when a profile has no model of its own — before this it tested such a profile without the fallback chain, so a pass in the playground did not prove a pass in production.

Five built-in profiles also gained a **"Use sample"** button that fills a realistic payload for you: `cmp.path_route`, `safety.ssh_guard`, `agent.task_relevance`, `agent.goal_completion` and `safety.command`. It is the quickest way to see what each profile expects.

## Integrating Decisions into Skills and Plugins

Because decision models are native to Evonic, integrating them into your own skills and plugins is straightforward. You don't need to manage endpoints, credentials, or protocol adapters — Evonic handles all of that behind the scenes through a stable routing contract (`decision-models/v1`).

### From a skill or plugin

When you build a skill or plugin that needs a decision, you reference the **profile name** rather than a model. Evonic routes the request to the right model, applies the schema, and returns a consistent result format — no matter which model or provider is behind it.

This means:

- **Swapping providers is a no-code change.** If you want to move from SystemOne to LiquidAI, you just update the profile in the UI. Your skill or plugin code stays exactly the same.
- **Consistent results.** Consumers always get the same invocation and result format, so you can write your logic once and trust it across models.

### Example: a skill that routes messages

Here's the idea in plain terms (illustrative pseudo-code):

```python
# Inside a skill handler — ask by profile, get a structured decision back
decision = sdk.call_decision_profile(
    profile="message_category",
    payload={"text": incoming_message}
)

if decision.category == "billing" and decision.confidence >= 0.90:
    # route to billing agent
    ...
else:
    # fallback handling
    ...
```

The exact SDK method name and shape depend on your skill/plugin framework, but the principle is the same: **ask by profile, get a structured decision back.**

## OpenCode Decision Models

*Introduced in v1.9.0.*

If you use **OpenCode** as a provider, nothing extra is required. OpenCode catalog entries are marked with the SystemOne protocol, and adding one creates a ready-to-use decision model:

- the adapter appends `/systemone` to the base URL,
- it sends `x-opencode-session` and a browser User-Agent,
- it uses the TypeSafe question shape.

The OpenAI structured decision adapter sends the same headers for OpenCode, so both routes work. Other providers are unchanged.

## Related

- [Models](/system/models) — creating a decision model and understanding LLM vs. Decision types
- [DMSS](/security/dmss) — how Evonic uses a decision model to review commands before they run
