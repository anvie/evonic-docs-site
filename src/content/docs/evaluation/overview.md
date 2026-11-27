---
title: Overview
description: Overview of the Evonic evaluation system — how it works and what's in this section.
sidebar:
  order: 0
---

The Evonic evaluation engine lets you test LLM performance across multiple domains with structured, repeatable, scoring-based evaluations. Each test goes through a multi-pass pipeline and earns **absolute points**; a run's total is the sum of what its own tests earned.

## What You'll Find Here

This section covers everything you need to know about evaluation in Evonic:

| Page | What It Covers |
|---|---|
| [Evaluation Workflow](/evaluation/evaluation-workflow) | The complete end-to-end pipeline: test loading, prompt resolution, LLM passes, scoring, and persistence |
| [Test Definitions](/evaluation/test-definitions) | How to author and organize test definition JSON files — domain configs, test format, expected outputs |
| [System Prompt Hierarchy](/evaluation/system-prompt-hierarchy) | How the 3-layer prompt resolution works (Domain → Level → Test), with overwrite vs append modes |
| [Evaluator Types](/evaluation/evaluator-types) | All built-in evaluator strategies: Keyword, Two-Pass, SQL Executor, Tool Call, and Custom evaluators |
| [Regex Evaluators](/evaluation/regex-evaluators) | Built-in regex patterns, scoring modes, and how to create custom regex evaluators |
| [Headless Mode](/evaluation/headless-mode) | Run evaluations from the command line without the web UI |

## Quick Summary

**The pipeline works like this:**

1. **Test Loading** — loads test definitions organized by domain and difficulty level (1–5)
2. **System Prompt Resolution** — resolves prompts through a 3-layer hierarchy
3. **PASS 1** — sends the full prompt to the LLM and receives a response
4. **Evaluator Routing** — routes the response to the right evaluator strategy
5. **PASS 2 (optional)** — extracts the final answer in a strict format for certain evaluators
6. **Scoring** — the evaluator returns a 0.0–1.0 score and a pass/fail status
7. **Points** — that score becomes `score × level × weight` points for the test
8. **Aggregation** — the run total is the plain sum of those points, also grouped per domain and level
9. **Persistence** — saves the run, each result's arithmetic and a test-set fingerprint to SQLite

See [Evaluation Workflow](/evaluation/evaluation-workflow) for the full breakdown, or jump straight to [Test Definitions](/evaluation/test-definitions) to start writing your own tests.

## Two Numbers, One Result

*Changed in v1.8.0.*

A finished run shows two numbers:

| Number | What it is | Where it comes from |
|---|---|---|
| **Score** (0–99.9) | The headline, folded into two digits | `100 × (1 - e^(-total_points / 150))` |
| **Total points** | The raw sum of the run's own tests | `Σ (score × level × weight)` |

The score is **derived, not stored as the raw result**. It depends only on the run's own points, so adding tests later never changes an old score, and more points never produce a lower one. Use the score to compare runs and read the leaderboard; use the point total when you want to know exactly how much work a run earned.

Because runs can execute different test sets, the leaderboard ranks best points **within one test set**, and `/history/compare` compares two runs only on the tests they share. See [Evaluation Workflow: Comparing Two Runs](/evaluation/evaluation-workflow#comparing-two-runs).

