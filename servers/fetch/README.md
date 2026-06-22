# @modelcontextprotocol/server-fetch

Fetch and convert web page content for LLM consumption.

## OpenClaw

```bash
openclaw config patch --file servers/fetch/openclaw.json5
openclaw gateway restart
```

## Claude Desktop

Add to `claude_desktop_config.json` from `servers/fetch/claude-desktop.json`.

## Tools

| Tool | Description |
|------|-------------|
| `fetch` | Fetch a URL and convert to Markdown/text |
