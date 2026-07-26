# AGENTS.md

Guidance for AI agents working in the **cloudflare/skills** repository.

## What this repository is

This is not a runnable web app or Workers project. It ships **Agent Skills**, slash **commands**, optional **rules**, and **MCP client configuration** for Cursor, Claude Code, and other skills-compatible agents. There is no root `package.json`, `docker-compose`, or `wrangler.toml`.

## Cursor Cloud specific instructions

### Dependencies

There is nothing to `npm install` at the repository root. Node.js and `npx` are only needed when exercising the [`skills` CLI](https://skills.sh) or proxying remote MCP servers via `mcp-remote` (see `mcp.json`).

On VM startup, the update script ensures `~/.cursor/skills/` contains symlinks into `skills/*` for local editing (names like `cloudflare-wrangler` → `skills/wrangler/`).

### Lint / test

This repo does not define a CI workflow or a root test suite. Reasonable checks before committing skill or config edits:

- Validate JSON: `python3 -m json.tool mcp.json`, `.cursor/plugin.json`, `.claude-plugin/*.json`
- Confirm each skill has `skills/<name>/SKILL.md` with YAML frontmatter (`name`, `description`)
- List skills from the checkout: `npx skills add . --list -y` (from repo root)

### Run / “hello world”

There is no long-running application to start. To verify the environment:

1. `npx skills add . --list -y` — should report **8 skills**
2. Read a skill through the Cursor symlink, e.g. `~/.cursor/skills/cloudflare-agents-sdk/SKILL.md`
3. Optional: remote MCP hosts in `mcp.json` are HTTPS endpoints (not started locally). `cloudflare-docs` may respond to unauthenticated probes; bindings/builds/observability typically require agent OAuth.

### Commands and layout

| Path | Purpose |
|------|---------|
| `skills/*/SKILL.md` | Core skill content |
| `commands/*.md` | `/cloudflare:build-agent`, `/cloudflare:build-mcp` |
| `rules/workers.mdc` | Optional Workers editing rule |
| `mcp.json`, `.mcp.json` | Bundled Cloudflare remote MCP servers |
| `.cursor/plugin.json` | Cursor Marketplace metadata |
| `.claude-plugin/` | Claude Code plugin marketplace metadata |

### Building real Workers apps

Skills describe how to scaffold **separate** projects (e.g. [agents-starter](https://github.com/cloudflare/agents-starter)) with `wrangler dev`. That workflow is out of scope for this repository unless you create a new project outside this tree.
