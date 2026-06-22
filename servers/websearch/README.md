# @zhafron/mcp-web-search

Web search via DuckDuckGo + URL content extraction. No API key required.

## OpenClaw

```bash
openclaw config patch --file servers/websearch/openclaw.json5
openclaw gateway restart
```

## Claude Desktop

Add to `claude_desktop_config.json` from `servers/websearch/claude-desktop.json`.

## Tools

| Tool | Description |
|------|-------------|
| `search_web` | Search the web (DuckDuckGo, with Bing/SearXNG fallback) |
| `fetch_url` | Extract content from a URL (HTML, PDF, Markdown, JSON, etc.) |
