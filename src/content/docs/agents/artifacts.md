---
title: Artifacts
description: Save, view, and manage persistent work outputs that survive across sessions.
sidebar:
  order: 4
---

Artifacts is Evonic's persistent file output system. It lets agents save reports, summaries, generated files, or any work result they want to keep beyond the current conversation session. Unlike temporary workspace files, artifacts are stored in a dedicated directory that persists independently of sessions.

---

## How It Works

Every agent has its own artifacts directory at `agents/<agent_id>/artifacts/`. When an agent saves an artifact, the file is stored there and becomes immediately accessible through the web UI and via file tool paths.

The system supports two modes:

- **Text mode** for markdown reports, code snippets, logs, and plain text files
- **Base64 mode** for images, PDFs, and other binary files

---

## Saving Artifacts

Agents use the built-in `save_artifact` tool to store files. This tool is always available and does not require any configuration.

### Text Files

```python
save_artifact(
    filename="report.md",
    content="# Analysis Report\n\nKey findings from this session...",
    mime_type="text/markdown",
    mode="text"
)
```

### Binary Files

For images, PDFs, or any binary content, set `mode` to `"base64"` and pass base64-encoded content:

```python
save_artifact(
    filename="chart.png",
    content="iVBORw0KGgoAAAANSUhEUgAA...",
    mime_type="image/png",
    mode="base64"
)
```

### Parameter Reference

| Parameter | Required | Description |
|-----------|----------|-------------|
| `filename` | Yes | The filename for the artifact (e.g. `report.md`, `output.json`). Must not contain path separators. |
| `content` | Yes | The file content. For text mode, pass plain text. For base64 mode, pass base64-encoded data. |
| `mime_type` | No | Optional MIME type hint (e.g. `text/markdown`, `application/json`, `image/png`). |
| `mode` | No | Set to `"text"` (default) or `"base64"`. |

---

## Accessing Artifacts

### Web UI

Every artifact appears in the agent's detail page under an **Artifacts tab**. *Updated in v1.3.0* — the tab is now **Finder-style**, with a familiar file-browser layout:

- **Icon and list views** — browse artifacts as a grid of category icons, or as a list, depending on your preference.
- **Previews** — images render as thumbnails and open in a lightbox; text and markdown files open in an in-browser viewer with markdown rendering. You can preview a file before downloading it.
- **Download & delete** — download any artifact, or remove one you no longer need, directly from the browser.
- **Source cleanup** — when an agent saves an artifact from a file on disk, it can ask for the source file to be cleaned up after the artifact copy is verified, keeping the workspace tidy.
- **Safer access controls** — artifacts are scoped per agent (cross-agent isolation), and preview/download URLs are scoped to the owning agent so other agents can't reach in.

### Via File Tools

Agents can read and manage their own artifacts using the `/_self/artifacts/` virtual path with any file tool:

```python
# Read an artifact
read_file(file_path="/_self/artifacts/report.md")

# List artifacts (via bash)
bash(script="ls /_self/artifacts/")
```

This works from any execution environment: local, Docker sandbox, SSH workplace, or Evonet-connected device. See the [\_/self/ Virtual Path](/agents/tools#the-_self-virtual-path) section in the Tools page for details.

---

### `fetch_artifact` Tool

*Introduced in v0.8.0.*

The `fetch_artifact` tool is the **reverse of `save_artifact`**—it lets agents copy a file from the host artifacts directory back into the sandbox execution environment for inspection or processing.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `filename` | string | The artifact filename to fetch (no path separators) |
| `dest_path` | string | Optional destination path (defaults to the working directory) |


**Example:**

```python
fetch_artifact(filename="chart.png", dest_path="/workspace/chart.png")
```

This is especially useful when an agent needs to analyze or modify a previously saved artifact. For example, a sub-agent that generates a chart can save it with `save_artifact`, and the parent agent can later fetch it back for inspection.

See [Tools: fetch_artifact](/agents/tools) for the full tool reference.

---

## Patch and Diff Files

*Introduced in v1.7.0.*

`.patch` and `.diff` files are **first-class** in Evonic — they are not just text files with an unusual extension.

### As chat attachments

You can drop a `.patch` or `.diff` into the chat composer like any other file. It is accepted, stored as an attachment, and the agent can read it with `read_attachment`. This is how you hand an agent a change to review or apply.

### In the artifact viewer

Open a `.patch` or `.diff` artifact — from the artifact modal or the **Agent Artifacts** tab — and it renders in a **diff viewer**:

- one card per changed file,
- old/new line gutters,
- word-level highlighting of what changed inside a line.

### In tool output

Tool parameters that carry a diff — the `patch` of a patch call, the `old_str`/`new_str` of `str_replace` — render with the same viewer inside the chat bubble. When the text has no hunk headers (a plain before/after snippet), it falls back to ordinary syntax highlighting instead of showing an empty diff.

:::note
Rendering is read-only. To *apply* a patch, use the [`patch`](/agents/tools) tool; the viewer is for reading what changed.
:::

## Key Characteristics

### Survive Session Deletion

Artifacts are stored independently of conversation sessions. Even if you clear the chat history or a session expires, the artifacts remain available.

### Cross-Agent Isolation

Each agent can only see its own artifacts. Agent A cannot read, modify, or delete artifacts belonging to Agent B. This ensures privacy and separation of work outputs.

### No Size Limit

There is no hard file size limit for artifacts. However, very large files may take longer to display in the web UI viewer.

---

## Use Cases

| Scenario | Example |
|----------|---------|
| **Research reports** | An analyst agent saves a full market research report with findings and recommendations |
| **Data exports** | A data agent saves extracted CSV data after processing a database query |
| **Image generation** | A creative agent saves generated images for later review |
| **Code output** | A developer agent saves compiled binaries or build artifacts |
| **Session summaries** | An agent saves a summary of its work at the end of a long session |

---

## Best Practices

- Use descriptive filenames with proper extensions so the web UI can serve them with the right MIME type
- For markdown reports, set `mime_type` to `"text/markdown"` for rich rendering in the viewer
- Group related outputs into a single artifact rather than saving many tiny files
- Clean up artifacts that are no longer needed to keep the workspace tidy

