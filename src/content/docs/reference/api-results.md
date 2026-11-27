---
title: "API: Results & History"
description: Endpoints for viewing evaluation results and managing history.
sidebar:
  order: 2
---

## Run Matrix

```http
GET /api/run/<run_id>/matrix
```

Returns the full result matrix for a completed run (same format as the live `/api/test_matrix`). Each cell carries `points`, `max_points`, `passed` and `count` alongside its status, and the response carries `total_points`, `max_points` and the folded `score`.

## Per-Cell Test Results

```http
GET /api/run/<run_id>/tests/<domain>/<level>
```

Returns individual test results for a specific domain/level cell.

**Response:**
```json
{
  "run_id": "a1b2c3d4-...",
  "domain": "math",
  "level": 1,
  "tests": [
    {
      "test_id": "math_add_1",
      "prompt": "Berapa 5 + 3?",
      "response": "Jawabannya adalah 8.",
      "expected": {"answer": "8", "type": "numeric"},
      "score": 1.0,
      "status": "passed",
      "weight": 1.0,
      "points": 1.0,
      "max_points": 1.0,
      "evaluator_id": "two_pass",
      "definition_hash": "9f2c1e7ab0d34c58",
      "details": {"extracted_answer": "8", "pass2_used": true},
      "duration_ms": 1234,
      "model_name": "default",
      "system_prompt": "You are a math tutor..."
    }
  ]
}
```

*Added in v1.8.0* — `weight`, `points`, `max_points`, `evaluator_id` and `definition_hash` record how each result was scored and which version of the test produced it. See [Evaluation: Scoring in Points](/evaluation/evaluation-workflow#6-scoring-in-points).

## Compare Two Runs

```http
GET /api/history/compare?a=<run_id>&b=<run_id>
```

Compares two runs on the tests they share. Both `a` and `b` are required.

```json
{
  "success": true,
  "common": {
    "count": 120,
    "unverified": 0,
    "a": {"total": 302.5, "max_points": 480.0, "passed": 96, "count": 120},
    "b": {"total": 318.0, "max_points": 480.0, "passed": 101, "count": 120},
    "diff": 15.5,
    "score_a": 86.7,
    "score_b": 88.0,
    "score_diff": 1.3
  },
  "changed": ["math_multi_step_3"],
  "only_a": ["legacy_test_1"],
  "only_b": ["new_test_7", "new_test_8"],
  "flipped": [
    {"test_id": "reasoning_logic_2", "domain": "reasoning", "level": 4,
     "a_status": "failed", "b_status": "passed"}
  ],
  "runs": {
    "a": {"run_id": 512, "model_name": "default", "total_points": 350.0,
          "max_points": 520.0, "tests_run": 121, "test_set_hash": "a3f0…"},
    "b": {"run_id": 530, "model_name": "default", "total_points": 366.5,
          "max_points": 520.0, "tests_run": 122, "test_set_hash": "b71c…"}
  }
}
```

| Field | Meaning |
|---|---|
| `common` | Tests both runs executed with the same definition; `a`, `b` and `diff` are points on those tests only, and `score_a` / `score_b` fold them |
| `unverified` | Shared tests from a run that predates definition hashes — compared, but their definitions may have changed |
| `changed` | Same test ID, different definition hash; excluded from the point comparison |
| `only_a`, `only_b` | Tests that only one run executed |
| `flipped` | Tests whose pass/fail status differs between the two runs |

`404` when either run does not exist, `400` when an ID is missing. The same comparison is rendered at `/history/compare?a=&b=`.

## Run Details

```http
GET /api/run/<run_id>
```

Returns run metadata, all test results, and statistics.

```json
{
  "run_info": {
    "run_id": "a1b2c3d4-...",
    "started_at": "2026-04-07 10:00:00",
    "completed_at": "2026-04-07 10:05:00",
    "model_name": "default",
    "overall_score": 0.82,
    "total_points": 302.5,
    "max_points": 480.0,
    "tests_run": 120,
    "test_set_hash": "a3f0…",
    "total_tokens": 15000,
    "total_duration_ms": 300000
  },
  "test_results": [...],
  "stats": {
    "status_counts": {"passed": 45, "failed": 20},
    "avg_score": 0.82,
    "total_tests": 65
  }
}
```

*Changed in v1.8.0* — `total_points`, `max_points`, `tests_run` and `test_set_hash` are the run's real result. `overall_score` is the legacy per-test average kept for old data; the headline score is derived from `total_points` (see [Evaluation: The Displayed Score](/evaluation/evaluation-workflow#8-the-displayed-score)).

## Delete Run

```http
DELETE /api/history/<run_id>
```

Deletes an evaluation run and all related data (test results, level scores, log files).

```json
{"success": true}
```

## V1 History API

### Last Run ID

```http
GET /api/v1/history/last/id
```

Returns the most recent run's metadata.

```json
{
  "run_id": "a1b2c3d4-...",
  "model_name": "default",
  "started_at": "2026-04-07 10:00:00",
  "completed_at": "2026-04-07 10:05:00",
  "status": "completed"
}
```

### Last Run: Domain/Level Results

```http
GET /api/v1/history/last/<domain>/<level>
```

Returns test results from the most recent run for a specific domain/level.

### Specific Run: Domain/Level Results

```http
GET /api/v1/history/<run_id>/<domain>/<level>
```

Returns test results for a specific run/domain/level combination. Includes full prompt, response, expected, score, and details for each test.

