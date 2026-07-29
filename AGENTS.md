# AGENTS.md

Guidance for AI agents working in the [Cloudflare Skills](https://github.com/cloudflare/skills) repository.

## Repository overview

This repo is documentation-only: Agent Skills (`SKILL.md`), slash commands (`commands/`), MCP server definitions (`mcp.json`), and Cursor/Claude plugin metadata. There is no application server, `package.json`, or automated test suite in-tree.

## Cursor Cloud specific instructions

### Environment

- **Install** (dashboard-managed): validates that all eight top-level skills exist with YAML frontmatter, plus `README.md` and `mcp.json`. No package manager install step is required.
- **Start**: none. No long-running dev service belongs in this repository.
- **Node.js** (v22 on the default image) is used when agents run `npx` for Cloudflare MCP servers defined in `mcp.json`.

### Lint / test / build

| Action | Command |
|--------|---------|
| Validate checkout (same as cloud `install`) | Run the install script from the environment dashboard, or manually verify each `skills/*/SKILL.md` and `commands/*.md` |
| Lint | Not configured in this repo |
| Unit/integration tests | Not configured in this repo |
| Build | Not applicable |

### Representative development flow

1. Edit a skill under `skills/<name>/SKILL.md` or a command under `commands/`.
2. Confirm frontmatter starts with `---` and includes `name` and `description`.
3. For agent-building tasks, read `skills/building-ai-agent-on-cloudflare/SKILL.md` or `commands/build-agent.md`.
4. For MCP server tasks, read `skills/building-mcp-server-on-cloudflare/SKILL.md` or `commands/build-mcp.md`.

### MCP servers

Remote MCP entries are in `mcp.json` (docs, bindings, builds, observability). They are started on demand via `npx mcp-remote` and require network egress.
