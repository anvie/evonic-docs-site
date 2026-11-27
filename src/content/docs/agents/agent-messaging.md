---
title: Agent Messaging
description: Agent-to-agent messaging, escalation, and approval workflows.
sidebar:
  order: 8
---

## Overview

Agents can communicate with each other directly using the **agent-to-agent messaging system**. This enables delegation, collaboration, and multi-agent workflows: for example, a triage agent forwarding a request to a specialist agent, or a code reviewer requesting approval from a senior agent.

## Core Tools

Three tools power the messaging system:

| Tool | Purpose |
|---|---|
| `send_agent_message` | Send a message to another agent (fire-and-forget: replies are auto-delivered) |
| `escalate_to_user` | Forward a message to the user's session |
| `resolve_agent_approval` | Approve or reject an agent's pending approval request |

### `send_agent_message`

Send an asynchronous message to another agent. The target agent processes the message in its own session. When the target finishes, their reply is **automatically forwarded** back to your user session: no polling required.

```
send_agent_message(target_agent_id: "reviewer", message: "Please review this code...")
```

### `escalate_to_user`

When an agent needs input it cannot resolve on its own, it can escalate a message to the human user's session. This is useful for approval requests, clarification questions, or any decision requiring human judgment.

```
escalate_to_user(message: "Should I deploy this to production?")
```

The user sees the escalation in their chat and can respond directly. The agent then receives the user's reply and continues.

### `resolve_agent_approval`

When Agent A sends a request to Agent B that requires approval (e.g., a tool call that triggers a safety check), Agent B can approve or reject it:

```
resolve_agent_approval(approval_id: "abc123", decision: "approve")
```

## Approval Escalation Flow

When an agent encounters a tool call that requires approval:

1. Agent executes a tool that triggers the safety checker
2. The safety checker holds the tool call pending user approval
3. The agent calls `escalate_to_user` to notify the human user
4. The user responds in their session
5. The agent resumes based on the user's decision

For agent-to-agent scenarios, Agent B can also call `resolve_agent_approval` to programmatically approve or reject pending requests from Agent A.



---

### Collapsible Inter-Agent Messages

*Introduced in v0.8.0.*

Messages exchanged between agents (`[AGENT/...]` format) now appear in the chat as **collapsible headers**. Instead of showing the full inter-agent conversation inline, the chat displays a compact header that can be expanded on demand:

```
[AGENT/siwa]  Click to expand...
```

This significantly reduces visual noise in multi-agent conversations. The full message content is still visible when expanded, maintaining transparency without cluttering the chat.

---

### Sub-Agent Delegation

The agent messaging system fully supports **sub-agent delegation**. When a parent agent spawns a sub-agent and sends it a message, the sub-agent processes the task and its final reply is automatically forwarded back to the parent's session.

Key points:
- Sub-agents use `send_agent_message` to communicate with their parent
- The passive reply rule also applies to sub-agents (they cannot reply-back to the parent mid-task)
- Sub-agents skip the planning phase for reduced latency

See [Sub-Agents](/agents/sub-agents) for the complete sub-agent system documentation.


## One-Shot Sessions

*Introduced in v1.8.0.*

Some callers do not want a conversation — they want one answer. `ask()` is the programmatic path for that: it delivers a `[TAG] message` to an agent in a fresh session, runs a normal turn, and returns the reply. Plugins and server code use it when they want an agent's configured model and limits rather than a direct provider call.

Two refinements in v1.8.0:

- **Optional `key`** — every call normally gets its own random session, `__agent__oneshot__<sender>_<random>`. Pass `key` and every call with the same sender and key shares `__agent__oneshot__<sender>_<key>`, so a follow-up question continues the earlier exchange instead of starting cold. The key accepts letters, digits, `_` and `-`, up to 64 characters.
- **One-shot callers wait, and never forward** — when the calling turn belongs to a one-shot session, `send_agent_message` waits for the reply inside the same call and does not forward it. There is no human chat to deliver it to, and a late reply would have no turn to land in. The reply goes back to the caller.

```python
from backend.agent_oneshot import ask

answer = ask(
    "reviewer",
    "Summarise the diff in PR #412.",
    sender="deploy_plugin",
    key="pr-412",          # same sender + key → same session next time
)
print(answer["reply"])
```

One-shot sessions are never turned into memory: the summarizer skips them, so a question and its answer cannot leave notes behind in the asked agent's knowledge base. They are removed after their TTL (two hours by default).

## Guard Rails

The messaging system enforces several layers of protection against abuse and infinite loops.

### Rate and scale limits

- **Self-messaging blocked**: An agent cannot send a message to itself
- **Per-pair rate limit**: Maximum **10 messages per minute** per sender→target pair
- **Global rate limit**: Maximum **30 messages per minute** per sender across all targets
- **Fan-out limit**: Maximum **5 unique targets** per 5-second window (one LLM turn)
- **Depth limit**: Maximum **3 hops** in a chain (A→B→C→stop) to prevent cascading loops
- **Duplicate guard**: Identical calls — same target, message, session and variables — from the same sender within **60 seconds** are refused, which catches a model that repeats itself

### Inter-Agent Restart Requires Approval

*Introduced in v0.2.6.*

When an agent sends a message to another agent that triggers a **platform restart** (e.g., the target agent calls `/restart` or triggers a self-update), the restart is **not executed automatically**. Instead:

1. The restart action is held pending **explicit user approval**
2. The calling agent receives a notification: *"Agent <target> wants to restart the platform. Approve?"*
3. The user must confirm via the approval flow before the restart proceeds

This prevents a cascading scenario where a sub-agent or delegated task accidentally triggers a platform-wide restart without human oversight.

### Loop prevention: passive reply rule

The most dangerous failure mode in multi-agent systems is a **ping-pong loop**: where two agents keep messaging each other indefinitely:

```
A → B  (asks B to do task)
B → A  (B has a question)
A → B  (A replies)
B → A  (B has another question)
...    (infinite)
```

To prevent this, the system enforces a **passive reply rule**:

> **An agent that received a task cannot use `send_agent_message` to reply back to the agent that sent it.** Instead, it must end its turn with a final answer.

When agent B finishes its turn, the system automatically forwards B's reply to A's session: no active send required. This auto-forwarding is handled by an internal `_on_final_answer` event listener that routes B's response back through the original message chain.

**Correct pattern:**

```
User (Y) → Agent A  (asks A to delegate task 123)
Agent A  → Agent B  (delegates task 123)

Agent B needs clarification:
  ✗ B.send_agent_message(A, "need clarification")  ← BLOCKED
  ✓ B ends turn: "I need clarification about X before I can proceed"
    → auto-forwarded to A's session

Agent A reads B's response:
  → A.escalate_to_user("B needs clarification about X")
  → User Y answers
  → A sends updated task to B (depth increments, still within limit)

Agent B completes task:
  → B ends turn with final answer
  → auto-forwarded to A
  → A relays result to User Y
```

This means **all escalation paths always flow upward** (toward the user), never sideways between peer agents.

### If you need human input from within a sub-task

Use `escalate_to_user` instead. This forwards the message to the agent's own human session. If agent B has no direct user channel, it should surface the question in its final answer: the calling agent A (which does have a user channel) will receive it and can escalate.

