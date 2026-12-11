---
title: Context Memory Path (CMP)
description: Understanding the standardization of agent memory state.
---

# Context Memory Path (CMP)

The **Context Memory Path (CMP)** is Evonic's standardized approach to managing agent memory. It ensures that no matter which LLM provider is used, the way context is injected, stored, and recalled remains consistent.

## Why CMP?

In earlier versions, memory management was often tied to the specific prompt format of the model. CMP abstracts this, creating a universal layer between the agent's "brain" and its "memory bank."

### Key Objectives
- **Consistency**: Every agent handles "remembering" and "forgetting" the same way.
- **Portability**: Memory states can be migrated between different models without losing context.
- **Structure**: Moves away from monolithic context windows toward structured, addressable memory blocks.

## How it Works

CMP divides memory into three primary tiers:

### 1. Short-Term (Working) Memory
This is the immediate conversation history. CMP manages the "sliding window" of the current session, ensuring that the most relevant recent turns are preserved while older ones are compressed or archived.

### 2. Episodic Memory
Structured logs of past interactions. When an agent needs to recall a specific event from two weeks ago, CMP queries the episodic store to inject that specific "episode" back into the working memory.

### 3. Semantic Memory (Knowledge Graph)
The highest level of abstraction. Fact-based knowledge (e.g., *"User prefers Python over JavaScript"*) is stored as entities and relations. CMP allows the agent to traverse this graph to find connected facts.

## CMP Integration Flow

When an agent processes a request:
1. **Analyze**: The system identifies key entities in the user request.
2. **Fetch**: CMP retrieves relevant semantic facts and recent episodic events.
3. **Inject**: These are formatted into a standardized `[MEMORY]` block at the top of the system prompt.
4. **Update**: After the response, any new facts discovered are committed back to the memory store via CMP.

## Routing a Turn with a Decision Model

*Introduced in v1.9.0.*

CMP keeps a conversation in **paths** — one deliverable each. When a new message arrives, something has to decide where it belongs. That work used to be a single LLM pass; now a fast decision model goes first.

### `cmp.path_route`

A profile called **`cmp.path_route`** classifies each message as one of four routes:

| Route | Meaning |
|---|---|
| **continue** | Keep working the active path |
| **return** | Go back to an earlier path and resume it |
| **dep_branch** | Start a new deliverable that builds on another path |
| **indep_branch** | Start an unrelated deliverable |

It also names the path it points to, chosen from up to **eight ranked candidate paths** (slots `p1`–`p8`).

**The fallback is the important part.** When the profile is off, has no model, or fails for any reason — a timeout, an error, low confidence, a malformed answer — the original single-pass LLM detector decides. So enabling this can only make routing cheaper, not riskier.

A decision-model turn also skips refreshing the active path's card; the existing mechanical fill covers it.

:::note[Coming from `agent.path_boundary`]
`cmp.path_route` replaces `agent.path_boundary`, which could only keep work on the active path. A model already assigned to the old profile is **carried over automatically** on upgrade.
:::

### Each path keeps its own task list

Tasks are now **snapshotted per CMP path**:

- a **new branch** starts with an **empty** task list;
- a **return** restores **that path's own** list, not whatever the last path left behind.

Before v1.9.0 every path shared one list, so returning to an old task could show you another task's checklist. A path suspended before this change returns with an empty list.

### Clearing a stale task list

A second profile, **`agent.task_relevance`**, decides whether an open task list still fits your new message. It is **off until you choose a model** for it in **Settings › General**.

| Situation | What happens |
|---|---|
| The message clearly moves to unrelated work | The task list is cleared |
| The message is a follow-up, extension, correction, question or approval | The list is kept |
| No model, or the call fails | The list is kept |

It deliberately does **not** run:

- on **plan-mode** lists,
- while a [`/goal`](/agents/slash-commands#goal) is active (the goal owns its tasks),
- on approvals,
- on turns CMP already branched or returned.

The bias is explicit: **wrongly clearing a live plan is worse than keeping a stale one.**

Both profiles have a "Use sample" button in the [Decision Models Playground](/system/decision-models#testing-in-the-bounded-playground), so you can try them before switching them on.

## Developer Note
If you are building custom plugins that interact with memory, use the `cmp_get_context()` and `cmp_update_state()` internal APIs rather than modifying the prompt directly.

