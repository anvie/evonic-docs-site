---
title: Lightpanda Browser
description: Give agents a fast, low-memory headless browser — read pages, click, fill forms, extract data and take screenshots.
sidebar:
  order: 10
---

## Overview

*Introduced in v1.7.0.*

**Lightpanda** is a headless browser written from scratch in Zig. It is not a Chromium fork: it uses roughly 16× less memory and runs about 9× faster than headless Chrome, which makes it a good fit for reading pages, crawling, and scripted extraction.

Evonic drives a **local Lightpanda binary**. There is no Docker image, no cloud service and no API key — the skill installs and runs its own executable, and starts Lightpanda's own MCP server on demand when an agent needs an interactive session.

:::caution[It is not Chrome]
WebGL and canvas are unavailable, and screenshots draw the **computed text layout with no CSS applied**. A PNG is a text outline, not a visual preview. Use `lightpanda_read` or `lightpanda_extract` when you need the actual content.
:::

## Installing the skill

1. Open the agent's **Skills** tab and add **Lightpanda Browser**.
2. If the binary is missing, run:

```bash
./evonic doctor --fix
```

`doctor` reports skill checks right next to plugin checks and can install what the skill is missing. You can also install the binary directly:

```bash
bash skills/lightpanda/scripts/install.sh
```

The skill is **lazy**: its nine tools only enter the agent's context after the agent calls `use_skill("lightpanda")`.

## The nine tools

| Tool | What it is for |
|------|----------------|
| `lightpanda_fetch` | Fetch one URL and return Markdown, HTML, a semantic tree, structured data, a PNG or a PDF. No session needed — the fastest single-page read. |
| `lightpanda_read` | Read the page currently loaded in this agent's browsing session, optionally navigating first. Keeps cookies, form input and the current page across calls. |
| `lightpanda_act` | One interaction: `goto`, `click`, `fill`, `press`, `select_option`, `set_checked`, `hover`, `scroll`, or a wait. |
| `lightpanda_extract` | Pull specific fields with a schema of CSS selectors — cheaper and more reliable than reading the whole page. |
| `lightpanda_screenshot` | Render the page, or one element, to a PNG and return the file path. |
| `lightpanda_run` | Run a deterministic **PandaScript** (multi-step automation) in the session, or as a one-shot CLI run. |
| `lightpanda_mcp` | Raw passthrough to any Lightpanda MCP tool — `evaluate`, `findElement`, `detectForms`, `getCookies`, and the rest. |
| `lightpanda_status` | Report the binary version, server pid/port/log, active sessions and safety settings. |
| `lightpanda_stop` | Free the browser's memory by stopping the server. A fresh one starts automatically on next use. |

### Which tool should I use?

| Goal | Tool |
|------|------|
| Read one page, no session needed | `lightpanda_fetch` |
| Read the page you are already on | `lightpanda_read` |
| Click, type, submit, scroll, wait | `lightpanda_act` |
| Pull specific fields with CSS selectors | `lightpanda_extract` |
| Save the text layout to a PNG | `lightpanda_screenshot` |
| Replay a deterministic multi-step script | `lightpanda_run` |
| Anything else in the MCP surface | `lightpanda_mcp` |
| Read a page behind a login | `lightpanda_cookies` + `lightpanda_fetch` |
| Something is broken | `lightpanda_status`, then `./evonic doctor` |
| Free the browser's memory | `lightpanda_stop` |

## Examples

### Read a documentation page

```
lightpanda_fetch(url="https://example.com/docs", dump="markdown")
```

`dump` also accepts `html`, `semantic_tree`, `semantic_tree_text`, `structured_data`, `png` and `pdf`. Output is capped at 200,000 bytes by default and truncation is always marked, so narrow the scope instead of raising the cap.

### Navigate, inspect, interact, re-read

```
lightpanda_act(action="goto", url="https://shop.example.com")
lightpanda_read(format="tree", max_depth=4)      # cheap outline, gives node ids
lightpanda_read(format="links", limit=50)        # discover targets
lightpanda_act(action="fill", selector="#q", value="zig")
lightpanda_act(action="press", key="Enter")
lightpanda_read(format="markdown")
```

Selectors are **plain CSS only**. Playwright-style prefixes such as `text=` or `role=` fail with `InvalidSelector`; use `lightpanda_mcp(tool="findElement", arguments={"role": "button", "name": "Sign in"})` for role or name lookups.

### Extract fields without reading the whole page

```
lightpanda_extract(url="https://news.example.com", schema={
  "headline": "h1",
  "author": ".byline",
  "links": [{"selector": "article a", "attr": "href"}]
})
```

A schema value can be:

| Value form | Meaning |
|------------|---------|
| `"h1"` | CSS selector, first match, inner text |
| `{"selector": "a", "attr": "href"}` | one element, one real HTML attribute |
| `[{"selector": "a", "attr": "href"}]` | a list of matches |

`attr` must be a genuine HTML attribute — `text`, `innerText` and `textContent` do not exist as pseudo-attributes, and `a@href` or `a::attr(href)` are rejected. A spec that matches nothing aborts the **whole** call, so keep speculative fields out of one schema.

## Reading strategy

A page has many representations and they cost very different amounts of context. Work down this list:

1. `tree` with `max_depth` first — a role/name outline with node ids.
2. `markdown` scoped with a `selector` instead of the whole document.
3. `links`, `structured_data` or `detectForms` when you need one specific dimension.
4. `html` last — it is the most expensive.

## Sessions

Interactive tools (`lightpanda_read`, `lightpanda_act`, `lightpanda_extract`, `lightpanda_screenshot`, `lightpanda_run`, `lightpanda_mcp`) share **one browsing session per agent**: the page, cookies and storage stay put between calls, so you can navigate, fill a form and read the result as three separate steps.

`lightpanda_fetch` is the exception. It shells out to `lightpanda fetch`, needs no server, and is the right choice for a one-off read.

If a session looks wrong or a page will not advance, call `lightpanda_stop` and retry — a fresh server and session are created automatically.

## Logged-in pages with `cookies.txt`

Cookies come from **one textarea**: **Settings → Skills → Lightpanda → Cookies**. Paste a Netscape `cookies.txt` export exactly as your browser extension writes it. There is nothing else to configure.

Each line has seven tab-separated columns — domain, includeSubdomains, path, secure, expiry, name, value — and `#HttpOnly_` lines and `#` comments are accepted.

```
# Netscape HTTP Cookie File
.x.com	TRUE	/	TRUE	1790000000	auth_token	...
.x.com	TRUE	/	TRUE	1790000000	ct0	...
```

The domain column decides which site each cookie belongs to, and Lightpanda filters the jar per host itself, so unrelated sites never share a session while same-site subdomains and redirects keep theirs. The pasted dump is materialised as a `0600` jar outside the repository.

`lightpanda_fetch` attaches the dump automatically (`use_cookies` defaults to `true`). The result reports `cookies: {source, domains, names}`, so always check which session was used.

### Managing the dump from chat

`lightpanda_cookies` reads and writes the same value as the textarea, so the UI and the agent never disagree:

```
lightpanda_cookies(action="status")                     # domains and cookie NAMES only
lightpanda_cookies(action="set", cookies="<the dump>", merge=true)
lightpanda_cookies(action="set", site="x.com", cookies="auth_token=...; ct0=...")
lightpanda_cookies(action="verify", url="https://x.com/i/lists/123", expect="@handle")
lightpanda_cookies(action="delete", site="x.com")
lightpanda_cookies(action="clear", confirm=true)
```

- `set` replaces the dump unless `merge=true`; a merge overwrites the same domain+path+name in place and keeps every other row.
- A bare `name=value; name2=value2` header carries no domain, so pair it with `site`.
- **Cookie values are never echoed back.** Every result — including error text — is redacted before it reaches the agent: values become `[REDACTED]`, and results carry names, domains and counts only plus `values_redacted: true`. `verify` redacts the fetched page body as well. There is no parameter that exports the dump; read the textarea in the settings page for that.

:::caution[Authenticated interaction is not available]
In Lightpanda 1.0.4 only `lightpanda_fetch` applies cookies. `lightpanda_run` in CLI mode reports `cookies.applied: false`, and the MCP interactive session cannot be seeded with cookies. Authenticated **reading** works; authenticated **interaction** does not. Say so instead of retrying.
:::

:::caution[Treat cookies as credentials]
Never paste them into chat, commits or a report. Do not use them to bypass paywalls, CAPTCHAs or rate limits, and do not scrape in violation of a site's terms.
:::

The earlier per-site profile editor was removed in v1.7.0 — the single dump is simpler and safer, because the domain column already does the per-site routing.

## Safety

| Setting | Default | What it does |
|---------|---------|--------------|
| **Block private networks** | on | Refuses localhost, private ranges and `.local`/`.internal` names after DNS resolution, so DNS rebinding is blocked. Disable it only for a trusted intranet host. |
| **Obey robots.txt** | off | Politeness default for every fetch. Turn it on before any crawl or bulk fetch. |
| **MCP host** | `127.0.0.1` | Interface the auto-started MCP server binds to. |
| **MCP port** | `9223` | Server port — change it if something else owns 9223. |
| **Binary path** | auto | Explicit `lightpanda` path; otherwise `$LIGHTPANDA_BIN`, then `skills/lightpanda/bin/`, then `PATH`. |

- Only `http` and `https` URLs are accepted. `file:`, `data:` and `javascript:` schemes are rejected before anything runs.
- **Telemetry is off** for every child process (`LIGHTPANDA_DISABLE_TELEMETRY=true`), and core dumps are suppressed.
- The browser identifies itself as `Lightpanda/<version>`. Keep fetches polite: one page at a time, no tight loops, honour `Retry-After`.
- Runtime state — server pid, session ids, logs, screenshots, downloads and saved scripts — lives in `~/.cache/evonic/lightpanda/`, never inside the repository.

## MCP server mode

The interactive tools talk to Lightpanda's own MCP server, which the skill starts on first use and stops with `lightpanda_stop`. It binds to `lightpanda_host:lightpanda_port` (default `127.0.0.1:9223`) and runs from the cache directory, so relative paths passed to `download` or `lightpanda_run` resolve there.

You do not have to use that server yourself — but if you already run Lightpanda's MCP server, point **MCP port** at it and the wrappers will use it.

## Limits worth remembering

- **No WebGL, no canvas.** Screenshots are text layout only; never judge styling from a PNG.
- **One browser context per process**, with 16 parallel pages maximum on one connection.
- **Heavy SPAs may render partially.** When content is missing, check the `goto` notes for a bot challenge, 403/429 or WebGL before retrying.
- **Pages behind a JS challenge usually cannot be read.** Report that instead of retrying.
- Keep `max_bytes` at its default and narrow the scope; a larger cap costs context, not time.

## Troubleshooting

| Symptom | Cause and fix |
|---------|---------------|
| `lightpanda binary not found` | Run `./evonic doctor --fix`, or `bash skills/lightpanda/scripts/install.sh`. |
| `cannot execute: required file not found` or a GLIBC error | musl/Alpine host — the release binaries need glibc ≥ 2.35 (x86_64) / 2.38 (arm64). Use a glibc distro or build from source. |
| Port 9223 already in use | Another process owns it: change **MCP port**, or call `lightpanda_stop`. |
| `InvalidSelector` | Selectors must be plain CSS. Use `findElement` with `role`/`name`. |
| Empty Markdown, HTTP 403/429 | Bot detection or rate limit. Slow down, honour robots.txt, or use the site's API. |
| Screenshot is unstyled | Expected — CSS is not applied when drawing. Verify content with `read`/`tree`/`extract`. |
| `NodeNotFound` on `press`/`fill`/`click` | The node vanished after a JS re-render. Re-inspect and use the fresh node id. |
| `no schema selector matched any element` | One field matched nothing or asked for a missing attribute. Split the schema; use a plain selector string for inner text. |

When you report a problem, attach the output of `lightpanda_status` — it has the binary version, server pid and port, active sessions and the safety settings.

## See also

- [Skill System](/skills/overview) — lazy versus eager loading
- [Tools](/agents/tools) — `web_fetch` for a plain, non-browser page read
- [`evonic doctor`](/cli/skills) — skill checks and fixes
