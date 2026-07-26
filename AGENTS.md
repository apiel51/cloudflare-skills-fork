# AGENTS.md

Guidance for Cloud Agents working in the **cloudflare/skills** repository.

## What this repo is

This is a **static Agent Skills plugin** (markdown skills, slash commands, Cursor rules, MCP config). There is no root `package.json`, no in-repo test suite, and no long-running application defined in the repository itself.

Skills instruct agents to scaffold **separate** Cloudflare Worker projects when users run `/cloudflare:build-agent` or `/cloudflare:build-mcp`.

## Cursor Cloud specific instructions

### Skill installation (local dev)

On VM startup, the update script symlinks repo skills into `~/.cursor/skills/` so Cursor loads them from the workspace checkout:

| Symlink in `~/.cursor/skills/` | Repo path |
|--------------------------------|-----------|
| `cloudflare-<skill-dir>` | `/workspace/skills/<skill-dir>` |

Eight skills: `agents-sdk`, `building-ai-agent-on-cloudflare`, `building-mcp-server-on-cloudflare`, `cloudflare`, `durable-objects`, `sandbox-sdk`, `web-perf`, `wrangler`.

Commands live at `/workspace/commands/` (`build-agent.md`, `build-mcp.md`). Workers rule: `/workspace/rules/workers.mdc`.

### MCP servers

Bundled remote HTTP MCP endpoints are in `.mcp.json`. They require outbound HTTPS. `cloudflare-bindings`, `cloudflare-builds`, and `cloudflare-observability` may return **401** without Cloudflare account auth; `cloudflare-docs` is the usual unauthenticated docs server.

`mcp.json` uses `npx mcp-remote` (stdio bridge); prefer `.mcp.json` for direct HTTP in Cursor.

### Lint / test / build

There are **no** repository-level lint, test, or build scripts. Validation is structural (all `skills/*/SKILL.md` files present with YAML frontmatter `name` and `description`).

### Optional toolchain (for exercising skills, not this repo)

When validating Worker-related skills end-to-end outside this repo:

- **Node.js** (v18+) and **npm** / **npx**
- **Wrangler** v4.x: `npx wrangler --version`
- **Docker**: only for `sandbox-sdk` local container flows
- **Chrome DevTools MCP**: only for `web-perf` audits against a live URL
- **Cloudflare account credentials**: deploy, remote bindings MCP, and some `wrangler dev --remote` flows

Local Worker dev pattern (temporary project, not committed here):

```bash
npx wrangler dev --port 8787
```

Default local URL: `http://127.0.0.1:8787`.

### Git hooks

No pre-commit or husky configuration in this repository.
