# AGENTS.md

Guidance for AI agents working in the **cloudflare/skills** repository.

## What this repository is

This is a **static content and plugin distribution** repository: Agent Skills (`skills/*/SKILL.md`), slash commands (`commands/`), Cursor rules (`rules/`), and MCP client configuration (`.mcp.json`, `mcp.json`). There is **no application server**, `package.json`, or root-level build step.

## Cursor Cloud specific instructions

### Runtime expectations

- **Node.js** is available on the VM (used for one-off validation and optional MCP bridges such as `mcp-remote` in `mcp.json`).
- **No dependency install** is required at the repo root after clone or pull.
- On this Cloud Agent image, workspace skills are typically **symlinked** into `~/.cursor/skills/` as `cloudflare-*` → `/workspace/skills/*`. Editing files under `/workspace/skills` is immediately visible to the agent host.

### Services

| Component | Required for this repo? | Notes |
|-----------|-------------------------|--------|
| Local HTTP app | No | Nothing to `wrangler dev` or `npm run dev` at root |
| `cloudflare-docs` MCP (`https://docs.mcp.cloudflare.com/mcp`) | Optional | Works without auth; good for doc search smoke tests |
| `cloudflare-bindings`, `cloudflare-builds`, `cloudflare-observability` MCP | Optional | Require valid Cloudflare access tokens when used |
| `chrome-devtools` MCP (`npx chrome-devtools-mcp@latest`) | Optional | Only when exercising the **web-perf** skill |

### Lint / test / validate

There is **no** ESLint, Prettier, or CI workflow in this repository.

Recommended local checks before committing skill or metadata changes:

1. **JSON validity** — `.mcp.json`, `mcp.json`, `.cursor/plugin.json`, `.claude-plugin/*.json`
2. **Skill frontmatter** — each `skills/*/SKILL.md` should start with YAML frontmatter (`---` blocks) including `name` and `description`
3. **Reference paths** — `skills/cloudflare/SKILL.md` lists `references:` entries; ensure matching folders exist under `skills/cloudflare/references/`

Example validation (run from repo root):

```bash
node -e "
const fs=require('fs');const path=require('path');
const skills=fs.readdirSync('skills').filter(d=>fs.existsSync(path.join('skills',d,'SKILL.md')));
['.mcp.json','mcp.json','.cursor/plugin.json'].forEach(f=>JSON.parse(fs.readFileSync(f)));
console.log('skills:', skills.length);
"
```

### MCP smoke test

```bash
curl -sS -X POST 'https://docs.mcp.cloudflare.com/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"smoke","version":"1"}}}'
```

Expect HTTP 200 and an SSE `initialize` result.

### Developing Workers apps (out of scope for *this* repo)

Individual skills (for example **wrangler**, **agents-sdk**, **building-ai-agent-on-cloudflare**) describe separate projects created with `npm create cloudflare@latest` or templates. Those apps use **Wrangler** (`wrangler dev`, deploy) and may need a **Cloudflare account** and API tokens—not this repository’s root layout.

## Commands and skills map

- `/cloudflare:build-agent` → `commands/build-agent.md` → `skills/building-ai-agent-on-cloudflare/`
- `/cloudflare:build-mcp` → `commands/build-mcp.md` → `skills/building-mcp-server-on-cloudflare/`

See [README.md](README.md) for installation paths for other agent hosts.
