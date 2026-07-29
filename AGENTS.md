# AGENTS.md

Guidance for AI agents working in the Cloudflare Skills repository.

## Repository overview

This repo is a **plugin and skills pack**, not a deployable application. It contains Agent Skills (`skills/*/SKILL.md`), slash commands (`commands/`), Cursor/Claude plugin metadata, and MCP server configuration (`mcp.json`). There is no `package.json`, no unit test suite, and no long-running dev server defined in-tree.

## Local validation

After checkout, confirm manifests parse and all eight top-level skills are present:

```bash
set -euo pipefail
for f in mcp.json .mcp.json .cursor/plugin.json .claude-plugin/plugin.json .claude-plugin/marketplace.json; do
  if [ -f "$f" ]; then
    node -e "JSON.parse(require('fs').readFileSync(process.argv[1],'utf8'))" "$f"
  fi
done
for skill in cloudflare wrangler agents-sdk durable-objects sandbox-sdk web-perf building-mcp-server-on-cloudflare building-ai-agent-on-cloudflare; do
  test -f "skills/${skill}/SKILL.md"
done
```

## Lint and tests

There are no repository-defined lint or automated test targets. Use the validation block above as the smoke check.

## Building or running Cloudflare apps

Workers, Agents SDK, and MCP server projects are created **outside** this repo (see README and skills such as `building-ai-agent-on-cloudflare` and `wrangler`). Node.js 18+ and `npx` are useful for optional MCP client wiring (`mcp.json` uses `npx mcp-remote` against Cloudflare’s hosted MCP endpoints).

## Cursor Cloud specific instructions

- **Install**: Run the validation block in “Local validation” (same as the Cloud Agent `install` script). No dependency lockfiles or `npm ci` step exists in this repository.
- **Start**: No `start` command is required; nothing must bind a port for work confined to this repo.
- **Services**: Do not expect `wrangler dev`, Docker, or databases to be started from this tree unless you scaffold a separate project per skill instructions.
- **MCP**: Remote servers are configured in `mcp.json`; testing them needs network egress and may require `npx mcp-remote` with valid Cloudflare credentials for full tool access.
- **Hello-world check**: Load `skills/cloudflare/SKILL.md` or a command under `commands/` to verify the plugin content agents are meant to consume.
