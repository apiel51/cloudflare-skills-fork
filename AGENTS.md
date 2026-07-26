# AGENTS.md

Guidance for AI agents working in this repository.

## What this repository is

This is the **Cloudflare Skills** plugin: markdown skills, slash commands, Cursor rules, and MCP server configuration. There is no `package.json`, Worker source, or local application server in this repo.

## Cursor Cloud specific instructions

### Services

No local services must run for day-to-day work on this repository. Optional integrations:

- **Hosted Cloudflare MCP** (configured in `.mcp.json` / `mcp.json`): requires outbound HTTPS. Use `Accept: application/json, text/event-stream` for Streamable HTTP MCP calls.
- **Node.js + `npx`**: only needed if you test the stdio MCP bridge via `mcp-remote` (see `mcp.json`).
- **Wrangler / Workers**: documented inside skills; used when scaffolding or testing *generated* projects outside this repo, not when editing plugin content here.

### Validate the plugin (lint / smoke test)

There is no ESLint or unit test suite in-repo. Use these checks after changing skills, commands, or JSON config:

```bash
# Every skill package must have SKILL.md
for d in skills/*/; do test -f "${d}SKILL.md" || echo "MISSING ${d}SKILL.md"; done

# JSON syntax
for f in .cursor/plugin.json .claude-plugin/plugin.json .claude-plugin/marketplace.json .mcp.json mcp.json; do
  jq empty "$f" || exit 1
done
```

### MCP smoke test (core integration)

```bash
curl -sS -X POST https://docs.mcp.cloudflare.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"smoke","version":"1.0"}}}'
```

A successful response includes SSE `event: message` with `serverInfo` for `docs-ai-search`.

### Install / use skills locally

See [README.md](README.md). For Cursor, skills can be installed from the marketplace or copied from `skills/` into `~/.cursor/skills/`.

### Commands

Slash command definitions live in `commands/` (`build-agent.md`, `build-mcp.md`). They reference skill paths under `skills/`.
