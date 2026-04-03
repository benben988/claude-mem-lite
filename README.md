# claude-mem-lite

Lightweight persistent memory plugin for Claude Code.

Forked from [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) — stripped down to essentials only.

## What it does

Three things:

1. **Manual save** — `POST /api/memory/save` to store a memory
2. **Search** — MCP tools + HTTP API (SQLite FTS5 + ChromaDB semantic search with BGE-M3)
3. **Context injection** — Auto-injects relevant memories at session start and after `/compact`

## What was removed from the original

- Auto note-taking pipeline (PostToolUse / Stop / UserPromptSubmit / SessionEnd hooks)
- SDK Agent, SessionManager, GeminiAgent, OpenRouterAgent
- Web viewer UI
- Session queue processor, Cursor integration
- ~20,000 lines of dead code

Result: ~21,000 lines vs ~40,000+ in the original.

## Architecture

```
Claude Code
├── SessionStart hook → worker start + context inject
└── MCP server (stdio) → search tools

Worker daemon (port 37777)
├── POST /api/memory/save
├── GET  /api/search
├── GET  /api/timeline
├── GET  /api/search/by-type
├── GET  /api/search/by-concept
├── GET  /api/search/by-file
├── GET  /api/timeline/by-query
├── POST /api/observations/batch
└── GET  /api/context/inject

Storage
├── SQLite (FTS5)
└── ChromaDB (BGE-M3 embeddings)
```

## Requirements

- Node.js 18+
- [Bun](https://bun.sh)
- Python 3.x + [uv](https://docs.astral.sh/uv/) (for ChromaDB)

## Installation

```bash
git clone https://github.com/benben988/claude-mem-lite.git
cd claude-mem-lite
npm install
npm run build-and-sync
```

Add to `~/.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "claude-mem-lite@benben988": true
  },
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear|compact",
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude/plugins/marketplaces/benben988/plugin/scripts/bun-runner.js ~/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs start",
            "timeout": 60
          },
          {
            "type": "command",
            "command": "node ~/.claude/plugins/marketplaces/benben988/plugin/scripts/bun-runner.js ~/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs hook claude-code context",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

## Usage

**Save a memory:**
```bash
curl -X POST http://127.0.0.1:37777/api/memory/save \
  -H "Content-Type: application/json" \
  -d '{"text":"memory content","project":"my-project","title":"optional title"}'
```

**Search:**
```bash
curl "http://127.0.0.1:37777/api/search?query=your+query&limit=10"
```

**Worker control:**
```bash
~/.bun/bin/bun ~/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs status
~/.bun/bin/bun ~/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs stop
~/.bun/bin/bun ~/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs start
```

## MCP tools

- `search` / `smart_search` — semantic + full-text search
- `smart_outline` / `smart_unfold` — structured navigation
- `timeline` — chronological view
- `get_observations` — fetch by ID

## License

AGPL-3.0 (same as original)
