# MCP Server Toolkit

A curated collection of Model Context Protocol (MCP) server configurations for AI agent tool access. Designed for OpenClaw but compatible with any MCP-enabled client (Claude Desktop, Claude Code, Cursor, etc.).

## MCP Servers

| Server | Package | Tools | Purpose |
|--------|---------|-------|---------|
| **time** | [`time-mcp`](https://www.npmjs.com/package/time-mcp) | `current_time`, `get_timezone`, `get_week_year` | Time awareness — get current time in UTC/local, timezone conversion |
| **websearch** | [`@zhafron/mcp-web-search`](https://www.npmjs.com/package/@zhafron/mcp-web-search) | `search_web`, `fetch_url` | Web search via DuckDuckGo (no API key required), URL content extraction |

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
    }
  }
}
```

### Cursor

Add to `.cursor/mcp.json`:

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
    }
  }
}
```

## Features

- **Zero API keys** — both servers work without paid API keys
- **No setup** — run via `npx`, no installation needed
- **Cross-platform** — works on Windows, macOS, Linux
- **MCP-compatible** — works with any MCP client
