# time-mcp

Current time in UTC/local, timezone lookup, week/year info.

## OpenClaw

```bash
openclaw config patch --file servers/time/openclaw.json5
openclaw gateway restart
```

## Claude Desktop

Add to `claude_desktop_config.json` from `servers/time/claude-desktop.json`.

## Tools

| Tool | Description |
|------|-------------|
| `current_time` | Get current time in UTC or a timezone |
| `get_timezone` | Timezone info by name |
| `get_week_year` | Week number and ISO week of the year |
