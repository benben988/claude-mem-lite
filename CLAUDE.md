# claude-mem-lite

Lightweight persistent memory plugin for Claude Code. Manual save + semantic search only.

## Architecture

- **SessionStart hook** → worker start + context inject
- **Worker daemon** (port 37777) → POST /api/memory/save, GET /api/search, GET /api/timeline
- **MCP server** (stdio) → search/timeline/get_observations tools
- **SQLite** (FTS5) + **ChromaDB** (BGE-M3 via benben988/chroma-mcp)

## Build

```bash
npm run build-and-sync
```

## File Locations

- **Source**: `~/Desktop/claude-mem-lite/src/`
- **Installed Plugin**: `~/.claude/plugins/marketplaces/benben988/`
- **Database**: `~/.claude-mem/claude-mem.db`
- **Chroma**: `~/.claude-mem/chroma/`
- **Logs**: `~/.claude-mem/logs/`
