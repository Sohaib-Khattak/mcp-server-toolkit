# MCP Server Toolkit

A curated collection of Model Context Protocol (MCP) server configurations for AI agent tool access. Designed for OpenClaw but compatible with any MCP-enabled client (Claude Desktop, Claude Code, Cursor, Windsurf, etc.).

## Servers

Each server has its own folder with self-contained config files:

| Server | Folder | Tools | Domain |
|--------|--------|-------|--------|
| **time** | [`servers/time/`](servers/time/) | `current_time`, `get_timezone`, `get_week_year` | ⏰ Time Awareness |
| **websearch** | [`servers/websearch/`](servers/websearch/) | `search_web`, `fetch_url` | 🌐 Web Search |
| **filesystem** | [`servers/filesystem/`](servers/filesystem/) | Read/write files, list/search dirs | 📁 File Operations |
| **fetch** | [`servers/fetch/`](servers/fetch/) | URL content extraction | 📄 Content Retrieval |
| **sequential-thinking** | [`servers/sequential-thinking/`](servers/sequential-thinking/) | Structured multi-step reasoning | 🧠 Problem Solving |
| **memory** | [`servers/memory/`](servers/memory/) | Knowledge graph persistence | 💾 Long-term Memory |

## Quick Install (all at once)

### OpenClaw

```bash
openclaw config patch --file ./openclaw-mcp-patch.json5
openclaw gateway restart
```

### Claude Desktop

Merge `servers/*/claude-desktop.json` into your `claude_desktop_config.json`.

## Per-Server Install

Each `servers/<name>/` folder contains:

| File | Purpose |
|------|---------|
| `README.md` | What the server does, its tools, install instructions |
| `openclaw.json5` | OpenClaw config patch fragment |
| `claude-desktop.json` | Claude Desktop config fragment |

Install individually:

```bash
# Example: install only the time server
openclaw config patch --file servers/time/openclaw.json5
openclaw gateway restart
```

## Work Domain Coverage

| Domain | Servers |
|--------|---------|
| **💻 Coding** | filesystem, sequential-thinking, fetch |
| **🔬 Research** | websearch, fetch, filesystem, memory |
| **✍️ Writing** | memory, sequential-thinking |
| **⚙️ Automation** | filesystem, fetch |
| **🤖 AI/LLMs** | memory, time |

## Features

- **No API keys required** — all servers work without paid API keys
- **Zero setup** — run via `npx`, no installation needed
- **Cross-platform** — works on Windows, macOS, Linux
- **Per-server isolation** — install only what you need
