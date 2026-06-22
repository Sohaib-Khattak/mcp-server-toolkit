# @modelcontextprotocol/server-filesystem

Read, write, search files and directories. Restrict to allowed paths.

## OpenClaw

```bash
openclaw config patch --file servers/filesystem/openclaw.json5
openclaw gateway restart
```

## Claude Desktop

Add to `claude_desktop_config.json` from `servers/filesystem/claude-desktop.json`.

## Tools

| Tool | Description |
|------|-------------|
| `read_file` | Read file contents |
| `write_file` | Write to a file |
| `list_directory` | List directory contents |
| `search_files` | Search files by pattern |
| `get_file_info` | File metadata |
| `move_file` | Move or rename files |
