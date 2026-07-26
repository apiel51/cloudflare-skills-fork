# AGENTS.md

Guidance for Cloud Agents working in the **Cloudflare Skills** repository (`cloudflare/skills`).

## What this repository is

This is a **content and plugin pack** for AI coding agents — not a deployable application. It ships Agent Skills, slash commands, Cursor rules, and MCP server configuration for building on the Cloudflare platform.

There is no `package.json`, no application server, and no Docker Compose stack in this repo. Validation means checking skill/plugin structure and (optionally) remote MCP connectivity — not starting a local web app.

## Cursor Cloud specific instructions

### Dependencies

No package install step is required. Node.js (v22+) is available on the VM for optional `npx` tooling (`skills`, `mcp-remote`, `wrangler` in downstream projects).

The VM update script symlinks repo skills into `~/.cursor/skills/` so Cursor loads them from the workspace checkout:

| Symlink in `~/.cursor/skills/` | Repo path |
|--------------------------------|-----------|
| `cloudflare-<skill-dir>` | `/workspace/skills/<skill-dir>` |

Eight skills: `agents-sdk`, `building-ai-agent-on-cloudflare`, `building-mcp-server-on-cloudflare`, `cloudflare`, `durable-objects`, `sandbox-sdk`, `web-perf`, `wrangler`.

In production, users install via Cursor Marketplace, `npx skills add https://github.com/cloudflare/skills`, or by copying skill folders per [README.md](README.md).

### Validation (lint / test equivalent)

Run this from the repository root to validate JSON manifests, all eight `SKILL.md` frontmatter blocks, commands, and rules:

```bash
python3 - <<'PY'
import json, re, sys
from pathlib import Path
root = Path(".")
errors = []
for jf in [root/"mcp.json", root/".mcp.json", root/".cursor/plugin.json",
           root/".claude-plugin/plugin.json", root/".claude-plugin/marketplace.json"]:
    json.loads(jf.read_text())
for skill_md in (root/"skills").glob("*/SKILL.md"):
    text = skill_md.read_text()
    m = re.match(r"^---\n(.*?)\n---", text, re.DOTALL)
    if not m or "name:" not in m.group(1) or "description:" not in m.group(1):
        errors.append(str(skill_md))
for cmd in (root/"commands").glob("*.md"):
    if not cmd.read_text().startswith("---"):
        errors.append(str(cmd))
if not (root/"rules/workers.mdc").exists():
    errors.append("missing rules/workers.mdc")
if errors:
    sys.exit(1)
print("All validations passed")
PY
```

### MCP servers

MCP configuration lives in `mcp.json` (stdio via `npx mcp-remote`) and `.mcp.json` (HTTP URLs).

| Server | Auth | Notes |
|--------|------|-------|
| `cloudflare-docs` | None | Public; use for doc search hello-world checks |
| `cloudflare-bindings` | OAuth / token | Returns 401 without credentials |
| `cloudflare-builds` | OAuth / token | Returns 401 without credentials |
| `cloudflare-observability` | OAuth / token | Returns 401 without credentials |

Quick connectivity check for the public docs server:

```bash
curl -sS -X POST "https://docs.mcp.cloudflare.com/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}'
```

`mcp.json` uses `npx mcp-remote` (stdio bridge); prefer `.mcp.json` for direct HTTP in Cursor.

### Building runnable Cloudflare apps (out of scope for this repo)

Skills describe how to scaffold **separate** projects (e.g. `npm create cloudflare@latest`, `wrangler dev` on port 8787). Those flows require Cloudflare account credentials and are not part of this repository's dev environment.

### Repository layout

| Path | Purpose |
|------|---------|
| `skills/` | Eight Agent Skills (`SKILL.md` + references) |
| `commands/` | Slash commands (`build-agent`, `build-mcp`) |
| `rules/` | Cursor rules (`workers.mdc`) |
| `mcp.json`, `.mcp.json` | MCP server wiring |
| `.cursor/plugin.json` | Cursor plugin manifest |
| `.claude-plugin/` | Claude Code marketplace metadata |
