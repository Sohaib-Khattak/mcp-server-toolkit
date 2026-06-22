# @modelcontextprotocol/server-memory

Persistent knowledge graph — store entities, relations, and observations across sessions.

## OpenClaw

```bash
openclaw config patch --file servers/memory/openclaw.json5
openclaw gateway restart
```

## Claude Desktop

Add to `claude_desktop_config.json` from `servers/memory/claude-desktop.json`.

## Tools

| Tool | Description |
|------|-------------|
| `create_entities` | Add entities to the knowledge graph |
| `create_relations` | Add relations between entities |
| `add_observations` | Add observations to existing entities |
| `search_nodes` | Search the knowledge graph |
| `open_nodes` | Open and read entity details |
| `delete_entities` | Remove entities from the graph |
| `delete_observations` | Remove specific observations |
| `read_graph` | Read the full knowledge graph |
