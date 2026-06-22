# @modelcontextprotocol/server-sequential-thinking

Structured, step-by-step reasoning for complex problem solving.

## OpenClaw

```bash
openclaw config patch --file servers/sequential-thinking/openclaw.json5
openclaw gateway restart
```

## Claude Desktop

Add to `claude_desktop_config.json` from `servers/sequential-thinking/claude-desktop.json`.

## Tools

| Tool | Description |
|------|-------------|
| `sequential_thinking` | Multi-step structured reasoning with thought tracking |
