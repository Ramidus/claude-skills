# claude-skills

Personal Claude Code skills collection.

## Skills

- `skills/` : HyperFrames skills (HTML to video), vendored from https://github.com/heygen-com/hyperframes (see `skills/HYPERFRAMES-LICENSE`).
- `skills/create-mcp-app`, `convert-web-app`, `migrate-oai-app`, `add-app-to-server`: MCP Apps skills from https://github.com/modelcontextprotocol/ext-apps (`plugins/mcp-apps/skills`).
- `examples/threejs-server`: Three.js MCP App example server from the same repo, kept as reference (not a skill). License: `examples/MCP-EXT-APPS-LICENSE`.

## Install

Copy the folders you want into `~/.claude/skills/` (user level) or `<project>/.claude/skills/` (project level).

```bash
cp -r skills/* ~/.claude/skills/
```
