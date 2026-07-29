# AGENTS.md

Guidance for AI agents working in the **Cloudflare Skills** repository.

## Repository overview

This repo is a **Cursor / Claude Code plugin** — not a deployable application. It ships:

- **Skills** under `skills/*/SKILL.md` (contextual guidance for Workers, Wrangler, Agents SDK, Durable Objects, Sandbox SDK, web perf, and MCP/agent builders)
- **Slash commands** in `commands/` (`build-agent.md`, `build-mcp.md`)
- **Cursor rule** `rules/workers.mdc`
- **MCP server definitions** in `mcp.json` and `.mcp.json` (remote Cloudflare MCP endpoints via `npx mcp-remote`)

There is no root `package.json`, no docker-compose, and no in-repo test suite.

## Cursor Cloud specific instructions

### Install and start scripts

The environment **install** and **start** scripts should remain minimal (for example `true` or `echo 'true'`). This repository does not require `npm install` at the root or a long-running dev server.

### What to run for validation

| Check | Command / action |
|-------|------------------|
| Plugin JSON | `jq empty mcp.json .cursor/plugin.json .claude-plugin/plugin.json` |
| Skill count | Eight top-level skills: `find skills -name SKILL.md` |
| Skill frontmatter | Each `skills/*/SKILL.md` should start with YAML frontmatter including `description:` |
| Slash commands | Read `commands/build-agent.md` or `commands/build-mcp.md` — paths reference `skills/building-*` |

There are **no** repository lint or test npm scripts. Do not expect `npm test` or `npm run lint` at the repo root.

### Services

| Service | Required? | Notes |
|---------|-----------|--------|
| Local app server | No | Nothing listens on a dev port in this repo |
| Remote Cloudflare MCP (`docs`, `bindings`, `builds`, `observability`) | Optional | URLs in `mcp.json`; started by the IDE via `npx mcp-remote` when configured |
| `wrangler dev` / Worker projects | No | Only when following skill instructions on a **separate** scaffolded project |

### Network / egress

Cloud Agent VMs may restrict outbound traffic. If `curl` to `https://docs.mcp.cloudflare.com/mcp` or `https://registry.npmjs.org` fails, remote MCP bridges and `npx`-based tooling will not work until egress allows those hosts (for example `*.cloudflare.com`, `registry.npmjs.org`). Local validation of markdown, JSON, and skill structure does not require egress.

### Demonstrating a working environment (hello world)

Core product behavior is **agent-readable skills and commands**, not a web UI:

1. Confirm eight `SKILL.md` files exist and parse frontmatter.
2. Load a skill (for example `skills/wrangler/SKILL.md`) and follow its documented workflow on a user project when asked.
3. For `/cloudflare:build-agent`, follow `commands/build-agent.md`, which points at `skills/building-ai-agent-on-cloudflare/`.

### Editing conventions

- Match existing skill structure: `SKILL.md` plus optional `references/` markdown.
- Keep plugin metadata in `.cursor/plugin.json`, `.claude-plugin/`, `mcp.json`, and `.mcp.json` consistent with README tables when adding MCP servers or skills.
