# Installation Guide

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Node.js | 18+ | https://nodejs.org |
| Bun | 1.0+ | `curl -fsSL https://bun.sh/install \| bash` |
| uv | latest | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Python | 3.9+ | via uv (auto-managed) |

Verify:
```bash
node --version   # v18+
bun --version    # 1.x
uvx --version    # 0.x
```

---

## Step 1 — Clone and build

```bash
git clone https://github.com/benben988/claude-mem-lite.git
cd claude-mem-lite
npm install
npm run build-and-sync
```

This will:
- Build the TypeScript source
- Sync to `~/.claude/plugins/marketplaces/benben988/`
- Start the worker daemon on port 37777

---

## Step 2 — Configure `~/.claude/settings.json`

Add the following to your Claude Code settings file:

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
            "command": "node /Users/YOUR_USERNAME/.claude/plugins/marketplaces/benben988/plugin/scripts/bun-runner.js /Users/YOUR_USERNAME/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs start",
            "timeout": 60
          },
          {
            "type": "command",
            "command": "node /Users/YOUR_USERNAME/.claude/plugins/marketplaces/benben988/plugin/scripts/bun-runner.js /Users/YOUR_USERNAME/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs hook claude-code context",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

Replace `YOUR_USERNAME` with your actual username (e.g. `mango`).

> **Note**: Use absolute paths, not `~`. The hook environment does not expand `~`.

### Register MCP search tools

> **Important**: Do NOT put MCP servers in `settings.json` — it has known loading bugs.
> Use `claude mcp add` instead, which writes to `~/.claude.json` and works reliably.

```bash
claude mcp add claude-mem-lite -s user -- node /Users/YOUR_USERNAME/.claude/plugins/marketplaces/benben988/plugin/scripts/mcp-server.cjs
```

This registers the MCP search tools (`search`, `timeline`, `get_observations`) for all sessions.

---

## Step 3 — Verify

Check the worker is running:
```bash
curl http://127.0.0.1:37777/api/health
# {"status":"ok","version":"1.0.0",...}
```

Test save:
```bash
curl -X POST http://127.0.0.1:37777/api/memory/save \
  -H "Content-Type: application/json" \
  -d '{"text":"installation test","project":"test","title":"install test"}'
# {"success":true,"id":1,...}
```

Test search:
```bash
curl "http://127.0.0.1:37777/api/search?query=installation+test&limit=3"
```

---

## Step 4 — Open a new Claude Code session

Close and reopen Claude Code. On startup you should see a context block injected:

```
[your_username] recent context, 2026-xx-xx ...

Legend: 🎯session 🔴bugfix 🟣feature ...
...
```

If you see this, the plugin is working correctly.

---

## Worker management

```bash
# Check status
~/.bun/bin/bun ~/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs status

# Stop
~/.bun/bin/bun ~/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs stop

# Start
~/.bun/bin/bun ~/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs start

# Restart
~/.bun/bin/bun ~/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs restart
```

---

## Updating

```bash
cd claude-mem-lite
git pull
npm run build-and-sync
```

---

## Data locations

| Data | Path |
|------|------|
| Database | `~/.claude-mem/claude-mem.db` |
| ChromaDB vectors | `~/.claude-mem/vector-db/` |
| Worker logs | `~/.claude-mem/logs/` |
| Settings | `~/.claude-mem/settings.json` |

---

## ChromaDB / semantic search

Semantic search uses ChromaDB with BGE-M3 embeddings via [benben988/chroma-mcp](https://github.com/benben988/chroma-mcp).

ChromaDB is started automatically by the worker on first search. Requires `uvx` to be in PATH.

If semantic search fails but text search works, check:
```bash
uvx --version
# Should resolve. If not, add uv to PATH:
export PATH="$HOME/.local/bin:$PATH"
```

---

## Troubleshooting

**Hook error on session start**
- Check absolute paths in `settings.json` (no `~`)
- Run the hook command manually to see the error:
  ```bash
  node /Users/YOUR_USERNAME/.claude/plugins/marketplaces/benben988/plugin/scripts/bun-runner.js \
    /Users/YOUR_USERNAME/.claude/plugins/marketplaces/benben988/plugin/scripts/worker-service.cjs \
    hook claude-code context
  ```

**Worker not starting**
- Check port 37777 is free: `lsof -i :37777`
- Check logs: `tail -f ~/.claude-mem/logs/worker-$(date +%Y-%m-%d).log`

**Semantic search not working (uvx not found)**
- The worker daemon may not inherit your shell PATH
- Add to `~/.claude-mem/settings.json`:
  ```json
  { "CLAUDE_MEM_CHROMA_ENABLED": "false" }
  ```
  to disable Chroma and use SQLite FTS only.
