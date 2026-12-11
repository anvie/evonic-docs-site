---
title: Knowledge Base
description: Manage agent knowledge files and the built-in read tool.
sidebar:
  order: 3
---

## Overview

Each agent has a knowledge base (KB) stored as files on the filesystem at `agents/<agent_id>/kb/`. The agent accesses these files at runtime using the built-in `read` tool: it does **not** load all files into the system prompt automatically.

This design keeps the system prompt lean while giving the agent access to large reference documents on demand.

## How It Works

1. You upload `.md` files to the agent's KB directory
2. The system prompt automatically includes a **file listing** so the agent knows what's available:
   ```
   ## Available Knowledge Files
   You can read these files using the `read` tool:
   - facilities.md (2.3 KB)
   - pricing.md (1.1 KB)
   - faq.md (4.5 KB)
   ```
3. During conversation, the agent calls `read("facilities.md")` when it needs that information
4. If the file is large, the tool returns a **truncated view** showing the remaining lines count (e.g., "Showing first 100 of 450 lines") so the agent knows more content is available
4. The tool returns the file content, which the agent uses to answer the user

## The Built-in `read` Tool

Every agent automatically has access to the `read` tool. It accepts a single `filename` parameter:

```json
{
  "name": "read",
  "description": "Read a knowledge base file.",
  "parameters": {
    "type": "object",
    "properties": {
      "filename": {
        "type": "string",
        "description": "The filename to read (e.g. 'facilities.md')"
      }
    },
    "required": ["filename"]
  }
}
```

### Security

The `read` tool is **sandboxed** to the agent's KB directory:
- Only bare filenames are accepted (no paths)
- `../` traversal is rejected
- Absolute paths are rejected
- The resolved path must stay within `agents/<agent_id>/kb/`

## Managing KB Files

### Via the Web UI

In the agent detail page, go to the **Knowledge** tab:

- **Upload**: click "Upload" to select a `.md` or `.txt` file
- **New File**: click "+ New File" to create an empty file and open the editor
- **Edit**: click "Edit" on any file to modify it inline
- **Delete**: click "Delete" to remove a file

### Via the API

**List files:**
```bash
curl http://localhost:8080/api/agents/bookstore_bot/kb
```

Response:
```json
{
  "files": [
    {"filename": "facilities.md", "size": 2345, "modified": 1712500000.0},
    {"filename": "pricing.md", "size": 1100, "modified": 1712400000.0}
  ]
}
```

**Read a file:**
```bash
curl http://localhost:8080/api/agents/bookstore_bot/kb/facilities.md
```

**Upload (multipart):**
```bash
curl -X POST http://localhost:8080/api/agents/bookstore_bot/kb \
  -F "file=@facilities.md"
```

**Create with content (JSON):**
```bash
curl -X POST http://localhost:8080/api/agents/bookstore_bot/kb \
  -H 'Content-Type: application/json' \
  -d '{"filename": "faq.md", "content": "# FAQ\n\n## Check-in time?\n14:00"}'
```

**Update:**
```bash
curl -X PUT http://localhost:8080/api/agents/bookstore_bot/kb/faq.md \
  -H 'Content-Type: application/json' \
  -d '{"content": "# FAQ\n\nUpdated content..."}'
```

**Delete:**
```bash
curl -X DELETE http://localhost:8080/api/agents/bookstore_bot/kb/faq.md
```

## Agent Self-Management via `/_self/`

Agents can manage their own KB files at runtime using the `/_self/kb/` virtual path with any file tool (`write_file`, `read_file`, `str_replace`). This path always resolves to the agent's KB directory on the Evonic server, regardless of where the agent's workspace is located.

```python
# Agent saves a new KB file
write_file(file_path="/_self/kb/meeting-notes.md", content="...")

# Agent reads its own KB file via file tool (alternative to the built-in read tool)
read_file(file_path="/_self/kb/meeting-notes.md")
```

This is especially useful for sandboxed agents (where the workspace is `/workspace` inside Docker) and agents using remote or tunnel [Workplaces](/agents/workplaces), where normal paths cannot reach the agent's home directory.

See [Tools: The `/_self/` Virtual Path](/agents/tools#the-_self-virtual-path) for full details.



## KB System v2

*Introduced in v0.8.0.*

KB System v2 adds three powerful capabilities to the knowledge base experience:

### Graph Traversal Tool

The new `graph_query` tool lets agents follow wiki-link connections between KB documents. If your KB files link to each other using `[[kb/filename]]` syntax, agents can traverse these connections to discover related information:

```python
graph_query(entity="Acme Corp", edge_type="mentions", hops=2)
```

### Enhanced Listing

The KB file listing now surfaces additional metadata:

- **Staleness indicators** — files not updated in a long time are flagged
- **Graph-awareness metadata** — inbound/outbound link counts are visible
- **Search filtering** — filter KB documents by name without scrolling

### Canonical `_kb_index.md`

A special `_kb_index.md` index file keeps the knowledge graph navigable. When this file exists in the KB directory, it serves as the canonical entry point for the agent, listing all available documents and their relationships.

### Coaching Prompts

Agents now receive automatic **coaching prompts** that instruct them to:
- Maintain KB graph links when creating new KB files
- Add `[[kb/...]]` wiki-links to related documents
- Update `_kb_index.md` when adding or removing KB documents

See [Tools: graph_query](/agents/tools) for the full tool reference.


## The KB Organizer

*Reworked in v1.8.0.*

The **KB Organizer** (also called the Vault Janitor) is a background sub-agent that keeps an agent's vault tidy: duplicate docs, missing links, stale frontmatter, broken wiki-links. It runs daily at the time set under **System › General › Models & Routing** (default 03:00), and on demand with `/kb-organize`.

It does real edits, not suggestions: it reads the vault with `Grep`, `Glob` and `read_file`, then fixes what it finds with `str_replace`, `write_file` and `delete_file`.

### What it works on

Since v1.8.0 the organizer does not wander the whole vault. It audits a **ledger-driven batch**, chosen in code before the agent starts:

1. **New docs** that have never been audited
2. **Changed docs** whose content moved since the last pass
3. **The longest-unaudited docs**, plus their linked neighbours

That fixes an old failure mode where new files were skipped forever. Heuristic findings — suspicious frontmatter, dangling links, repeated names — are pre-computed in code and handed over as **candidates to verify**, because many are false positives. The agent judges them instead of trusting them.

The agent is then kept on the listed focus docs: it may explore only to check them, and **vault-wide searches are forbidden**. `privnt/` is not scanned at all.

### Why it is careful

- **Two tool calls per step.** Extra calls are dropped, so a small-context model cannot overflow in one turn.
- **A smaller Read window** — 3000 characters per read instead of the normal page.
- **At least one concrete fix every two or three docs**, so a run cannot spend its budget reading.
- **Manual runs keep their session for 7 days**, so you can inspect what happened.

### Which model it uses

The organizer picks its model in this order:

1. The **KB Organizer model** in System settings
2. The `EVOMEM_KB_ORGANIZER_MODEL` environment variable
3. The parent agent's own model

Its fallbacks come from the **KB Organizer model & fallbacks** chain. With none configured, a distinct organizer model falls back to the global default model; otherwise the runtime walks the default model's own chain.

:::tip[Read before you trust]
A single tidy pass is not a guarantee. Open the Session State panel or the organizer's session to see what it changed, especially after the first run on a large vault.
:::

## The 3D Knowledge Graph

*Introduced in v1.7.0 — replaces the previous d3 + SVG renderer.*

The **Knowledge** tab draws your documents as a 3D graph: documents are nodes, `[[wiki-links]]` are edges. The renderer is WebGL (three.js), so it stays smooth with tens of thousands of nodes instead of stalling the page.

### What you see

- **It orbits by default.** The graph turns slowly so you can read the shape of a vault without touching anything.
- **Click to fly in.** Clicking a node — or a search result — stops the orbit, flies the camera to that node and opens a balloon with its title and description. Clicking the balloon opens the editor.
- **Big nodes are important.** Nodes are drawn larger the more references they receive, and **lightly referenced nodes hide as you zoom out** (level of detail). Zoom in and they come back.
- **Free orbiting.** Once you grab the canvas, the camera is yours; there is no forced camera path.

### Behind the scenes

- The force layout runs in a **Web Worker**, so layout never blocks the rest of the page.
- Nodes and edges are drawn as single draw calls rather than one DOM element per link, which is what makes a large graph cheap.
- Thumbnail nodes are ordered by depth so the front-most nodes are drawn last.

:::note
The graph is a **view**, not storage. Editing a node edits the Markdown document; deleting one deletes the file. Nothing about your KB layout depends on the renderer.
:::

### Previewing a wiki-link

Clicking a `[[wiki-link]]` in a session opens a preview card with the target document's title and description. *Fixed in v1.9.0:* previews now work in **sub-agent, explorer and organizer rooms** too. Those rooms use a logical agent id that does not exist in the `agents` table, so the preview used to look up the wrong owner and stay empty. The real KB owner is resolved for previews and avatars, while chat, stream, plan-file and background-job endpoints keep using the session's own id.

### Finding things in a big vault

- Use the graph's search box to jump: typing a title and picking a result flies the camera to that node.
- For an agent's own navigation, `recall(mode="paths")` returns the directories it has actually worked in — a cheap way to find the right folder before searching. See [Tools: recall](/agents/tools#recallmodepaths).

## Best Practices

- **Keep files focused**: one topic per file (pricing, FAQ, policies, etc.)
- **Use descriptive filenames**: the agent sees these names and decides which to read
- **Include headers**: markdown structure helps the agent find relevant sections
- **Don't duplicate system prompt content**: put static persona in the system prompt, reference data in KB files
- **Keep files reasonable in size**: very large files consume tokens when read

