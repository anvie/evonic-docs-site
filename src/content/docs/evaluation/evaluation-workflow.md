---
title: Evaluation Workflow
description: How the multi-pass LLM evaluation pipeline works end-to-end.
sidebar:
  order: 1
---

## Overview

The evaluation engine tests LLMs across multiple domains with increasing complexity. Each test goes through a structured pipeline that produces a normalized score.

## Pipeline Steps

### 1. Test Loading

The engine loads test definitions from `evaluator/test_definitions/<domain>/level_<n>/test_*.json`. Tests are organized by domain and level (1-5), with level weights matching the level number (level 3 tests count 3x).

### 2. System Prompt Resolution

System prompts are resolved using a 3-layer hierarchy:

```
Domain prompt → Level prompt → Test prompt
```

Each layer can either **overwrite** (replace) or **append** (concatenate) the prompt from the layer above. See [System Prompt Hierarchy](/evaluation/system-prompt-hierarchy) for details.

### 3. PASS 1: Full LLM Response

The engine sends the resolved system prompt + user prompt to the LLM and receives a complete response with reasoning.

```
System: "You are a math tutor..."
User: "What is 15 * 7?"
→ LLM: "Let me calculate: 15 * 7 = 105. The answer is 105."
```

Thinking tags (`<think>...</think>` or Gemma 4 format) are automatically stripped from the response.

### 4. Evaluator Routing

Based on the test's `evaluator_id`, the response is routed to the appropriate evaluator strategy:

| Evaluator | When Used |
|---|---|
| `KeywordEvaluator` | Conversation, fluency tests |
| `TwoPassEvaluator` | Math, reasoning, health |
| `SQLExecutorEvaluator` | SQL generation tests |
| `ToolCallEvaluator` | Tool/function calling tests |
| `CustomEvaluator` | Regex, LLM-judge, or hybrid |

### 5. PASS 2: Answer Extraction (Optional)

For evaluators that use PASS 2 (math, SQL, tool calling), a second LLM call extracts just the final answer in a strict format:

```
System: "Extract ONLY the numeric answer from this response."
User: "Let me calculate: 15 * 7 = 105. The answer is 105."
→ LLM: "105"
```

This separated extraction improves scoring accuracy by removing reasoning noise.

### 6. Scoring in Points

Each evaluator still produces a `score` from 0.0 to 1.0 and a pass/fail status. What changed in v1.8.0 is what happens next: the score becomes **absolute points**.

```
points     = score × level × weight
max points = level × weight
```

A level-3 test with weight `1.0` is worth 3 points, so a perfect answer earns 3 and a half answer earns 1.5. Weight defaults to `1.0` and can be set per test. Status keeps the same threshold as before: `passed` when the score is at least 0.7.

### 7. Aggregation

A run's total is the **plain sum** of the points its own tests earned — no division and no second weighting pass:

```
total_points = Σ (score × level × weight)   over the tests the run executed
```

Skipped tests do not count. The engine also sums the same points per domain and per domain/level cell, which is what the matrix and the domain breakdown show.

Every result row stores its own arithmetic (`weight`, `max_points`, `points`), the evaluator id and a definition hash. Each run stores how many tests it ran and a **test-set fingerprint** of their definitions. Together, those mean adding a test tomorrow cannot change the total of a run that finished today.

### 8. The Displayed Score

The headline number is a folded version of the point total:

```
score = 100 × (1 - e^(-total_points / 150))
```

It is capped at 99.9 and rounded to one decimal. Some anchor points: 50 points → 28.3, 100 → 48.7, 200 → 73.6, 367 → 91.4, 600 → 98.2.

Two properties matter:

- It depends only on the run's own points, so a change to the test set never moves an old score.
- More points never give a lower score, so ranking by score is the same as ranking by points.

:::note[Which number am I looking at?]
The **score** (0–99.9) appears in the run card, completion modal, history list and detail, compare page, leaderboard and written summary. The **raw total** is still there as `total_points` on the run detail and in the API. They are two views of one result, not two results.
:::

### 9. Persistence

All results are saved to SQLite:

- `evaluation_runs`: run metadata, `total_points`, `tests_run` and the test-set fingerprint
- `test_results`: per-domain/level aggregate
- `individual_test_results`: every test with prompt, response, points, weight, evaluator id and definition hash
- `level_scores`: aggregated per domain/level

## Comparing Two Runs

*Introduced in v1.8.0.*

`/history/compare?a=<run_id>&b=<run_id>` puts two runs side by side on the tests they share. It separates:

- **Common** — tests both runs executed with the same definition, showing each side's points and the difference
- **Changed** — the same test ID with a different definition hash, left out of the point comparison
- **Only in one run** — listed, not scored
- **Flipped** — a test that passed in one run and failed in the other

A run from before definition hashes existed is still compared, but its shared tests are counted as `unverified` because their definitions may have changed. The same payload is available from `GET /api/history/compare`.

**Example:** compare a run before and after a prompt rewrite. If you changed ten tests between the runs, they appear under **changed** instead of inflating or deflating the difference. The remaining common tests answer one question honestly: did the model get better?

## Agentic KB Organizer Evals

*Introduced in v1.8.0.*

Eleven `kb_org_*` tests (levels 3–5, domain `knowledge_builder`) run the production tidy pass instead of mocking it:

- the **live planner prompt** is rendered and used
- real `Read`, `Grep`, `Glob`, `str_replace`, `write_file` and `delete_file` calls run against a temporary vault
- the loop runs under the **production per-step cap**, and the result records why it stopped: `final`, `max_turns`, `llm_error` or `duplicate_loop`
- every tool path is contained to the vault

Scoring covers real fixes, no-harm traps (text that must not be rewritten or deleted), edit discipline, and an honest summary of what changed. Treat the tests as a check on the organizer's judgement, not only on its output.

## Tool-Calling Evals: One Workspace, One Turn Cap

*Changed in v1.8.0.*

The `write_file`, `read_file`, `bash`, `runpy` and `str_replace` mocks share **one workspace** during a tool-calling test. A file written by `write_file` can be read back by `read_file`, every part of a chained bash script runs, and `runpy` shows literal prints — much closer to what an agent does for real.

Runs stop at **50 turns** (`max_tool_turns` can lower that per test). A run still calling tools at the cap is penalised: its score is halved, a passing result is marked failed, and its details record `max_turns_exceeded` with the cap and the penalty. That separates "answered with tools" from "never stopped calling tools".

### The tool-calling loop

1. The prompt and tool definitions are sent to the LLM.
2. The LLM answers with `tool_calls`.
3. The engine executes those calls against the mock workspace and tool fixtures (`evaluator/test_definitions/tools/*.json`).
4. The results go back to the LLM.
5. Repeat until the LLM gives a final text answer or the turn cap is reached.

The evaluator then checks which tools were called and with which arguments.

## Real-Time Updates

During evaluation, the engine pushes log messages to a queue. The frontend polls `/api/log_poll` to display live progress, including:
- Current domain and level being tested
- Per-test pass/fail status
- Token usage and timing
- A color-coded progress matrix

*Changed in v1.9.0:* after **Run code**, the LLM Evaluation Dashboard names the model it ran by its **display name** rather than its upstream model id — so the dashboard matches what you picked in the model list.

