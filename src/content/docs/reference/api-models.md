---
title: "API: Models"
description: Endpoints for listing models, listing picker choices, and exporting or importing model configuration.
sidebar:
  order: 5
---

# Models API

Endpoints for reading model configuration and moving it between installations. All of them require an authenticated dashboard session.

## List Models

```http
GET /api/models
```

Returns every configured model. Sensitive fields (`api_key`) are stripped from the response.

```json
{
  "models": [
    {
      "id": "deepseek-chat",
      "name": "DeepSeek Chat",
      "type": "llm",
      "provider": "deepseek",
      "model_name": "deepseek-chat",
      "enabled": 1,
      "vision_supported": 0,
      "context_window": 65536
    }
  ]
}
```

## Model Choices

```http
GET /api/models/choices
```

The **enabled chat models** with the fields the shared model picker displays. This is the endpoint behind [`evModelPicker`](/plugins/sdk#model-picker).

```json
{
  "models": [
    {
      "id": "deepseek-chat",
      "name": "DeepSeek Chat",
      "provider": "deepseek",
      "provider_name": "DeepSeek",
      "model_name": "deepseek-chat",
      "context_window": 65536,
      "max_tokens": 32768,
      "thinking": 0,
      "thinking_budget": 0,
      "vision_supported": 0,
      "temperature": null,
      "is_default": true
    }
  ]
}
```

It never returns an API key or a provider endpoint.

## Export Model Configuration

```http
GET /api/models/export
GET /api/models/export?id=<model-id>
GET /api/models/export?id=<model-id>&id=<model-id>
```

Downloads a JSON file containing models and the providers they use.

| Parameter | Description |
|---|---|
| `id` | Optional, repeatable. Export only these models. With none, every model is exported |

The response is an attachment:

- `evonic-models-YYYYMMDD.json` when exporting everything
- `evonic-model-<id>-YYYYMMDD.json` when exporting one model

If none of the requested IDs exist, the endpoint answers `404` with `{"error": "Model not found"}`.

```json
{
  "format": "evonic-models/v1",
  "exported_at": "2026-11-27T04:30:00+00:00",
  "providers": [
    {
      "id": "deepseek",
      "name": "DeepSeek",
      "type": "remote",
      "adapter_key": null,
      "api_format": "openai",
      "enabled": true,
      "base_url": "https://api.deepseek.com"
    }
  ],
  "models": [
    {
      "id": "deepseek-chat",
      "name": "DeepSeek Chat",
      "type": "llm",
      "provider": "deepseek",
      "model_name": "deepseek-chat",
      "max_tokens": 32768,
      "timeout": 60,
      "thinking": false,
      "thinking_budget": 0,
      "reasoning_effort": null,
      "temperature": null,
      "enabled": true,
      "is_default": false,
      "model_max_concurrent": 3,
      "vision_supported": false,
      "context_window": 65536,
      "capabilities": {
        "version": "model-capabilities/v1",
        "operations": { "chat": "advertised" },
        "schema_versions": [],
        "confidence": "unsupported",
        "data_egress": ["public"]
      },
      "base_url": null
    }
  ]
}
```

### What is deliberately missing

- **No credentials** — no API keys, OAuth tokens or provider connection options.
- **No unsafe URLs** — a `base_url` carrying userinfo, a query string or a fragment is dropped (`null`).
- **No default flag** — `is_default` is always `false`.
- **No unused providers** — only providers referenced by an exported model are included.

## Import Model Configuration

```http
POST /api/models/import
```

Imports the body of an export file. Each model is validated as if it were being created by hand.

**Request:**

```json
{
  "data": {
    "format": "evonic-models/v1",
    "providers": [],
    "models": []
  },
  "dry_run": true
}
```

| Field | Type | Description |
|---|---|---|
| `data` | object | The export document (`format`, `providers`, `models`) |
| `dry_run` | bool | Optional. Validate and report the plan without writing anything |

**Response:**

```json
{
  "success": true,
  "dry_run": false,
  "providers": {
    "create": ["deepseek"],
    "existing": ["openrouter"],
    "errors": []
  },
  "models": {
    "create": [{ "id": "deepseek-chat", "name": "DeepSeek Chat" }],
    "skipped": [{ "id": "gpt-4o", "name": "GPT-4o", "reason": "already exists" }],
    "errors": [{ "id": "broken-model", "error": "name is required" }]
  },
  "needs_credentials": ["deepseek"]
}
```

The import behaves as follows:

- **Existing models are skipped** — a model whose ID is taken is never modified.
- **Existing providers are reused untouched** — their credentials are left alone.
- **Missing providers are created without credentials** — they are listed in `needs_credentials` so you can add the key in provider settings.
- **The default model is never chosen** — `is_default` in the file is ignored.
- **Invalid entries do not stop the rest** — each is reported by ID with a reason, and valid models still import.
- **Limits** — at most 100 providers and 500 models per file.

**Errors:**

| Status | When |
|---|---|
| `400` | The payload is not a model configuration, the format is wrong, a list is malformed, or the entry limits are exceeded |
| `404` | *(export only)* No requested model ID exists |

See [Models: Export and Import](/system/models#export-and-import-model-configuration) for the UI workflow.

## Related

- [Models](/system/models) — the model page these endpoints back
- [API: Agents](/reference/api-agents) — agents that reference these models
