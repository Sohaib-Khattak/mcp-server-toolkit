# MCP Server Toolkit

A curated collection of Model Context Protocol (MCP) server configurations for AI agent tool access. Designed for OpenClaw but compatible with any MCP-enabled client (Claude Desktop, Claude Code, Cursor, Windsurf, etc.).

## MCP Servers

| # | Server | Package | Tools | Domain |
|---|--------|---------|-------|--------|
| 1 | **time** | [`time-mcp`](https://www.npmjs.com/package/time-mcp) | `current_time`, `get_timezone`, `get_week_year` | ⏰ Time Awareness |
| 2 | **websearch** | [`@zhafron/mcp-web-search`](https://www.npmjs.com/package/@zhafron/mcp-web-search) | `search_web`, `fetch_url` | 🌐 Web Search |
| 3 | **filesystem** | [`@modelcontextprotocol/server-filesystem`](https://www.npmjs.com/package/@modelcontextprotocol/server-filesystem) | Read/write files, list/search dirs, get metadata | 📁 File Operations |
| 4 | **fetch** | [`@modelcontextprotocol/server-fetch`](https://www.npmjs.com/package/@modelcontextprotocol/server-fetch) | Web content fetching & conversion | 📄 Content Extraction |
| 5 | **sequential-thinking** | [`@modelcontextprotocol/server-sequential-thinking`](https://www.npmjs.com/package/@modelcontextprotocol/server-sequential-thinking) | Structured multi-step reasoning | 🧠 Problem Solving |
| 6 | **memory** | [`@modelcontextprotocol/server-memory`](https://www.npmjs.com/package/@modelcontextprotocol/server-memory) | Knowledge graph persistence (entities, relations, observations) | 💾 Long-term Memory |

## Work Domain Coverage

| Domain | MCP Servers |
|--------|-------------|
| **💻 Coding** | filesystem, sequential-thinking, fetch |
| **🔬 Research** | websearch, fetch, filesystem, memory |
| **✍️ Writing** | memory, sequential-thinking |
| **⚙️ Automation** | filesystem, fetch |
| **🤖 AI/LLMs** | memory, time |

## Installation

### OpenClaw

```bash
openclaw config patch --file ./openclaw-mcp-patch.json5
openclaw gateway restart
```

### Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "time": {
      "command": "npx",
      "args": ["-y", "time-mcp"]
    },
    "websearch": {
      "command": "npx",
      "args": ["-y", "@zhafron/mcp-web-search"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    },
    "fetch": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-fetch"]
    },
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    },
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

### Cursor

Add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "time": { "command": "npx", "args": ["-y", "time-mcp"] },
    "websearch": { "command": "npx", "args": ["-y", "@zhafron/mcp-web-search"] },
    "filesystem": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"] },
    "fetch": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-fetch"] },
    "sequential-thinking": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"] },
    "memory": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-memory"] }
  }
}
```

## Features

- **No API keys required** — all servers work without paid API keys
- **Zero setup** — run via `npx`, no installation needed
- **Cross-platform** — works on Windows, macOS, Linux
- **MCP-compatible** — works with any MCP client (OpenClaw, Claude Desktop, Claude Code, Cursor, Windsurf)
