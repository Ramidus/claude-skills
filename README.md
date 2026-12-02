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

## Video and screenwriting skills (added 2026-12)

| Skills | Source | License |
|---|---|---|
| `remotion-*` (14) | https://github.com/remotion-dev/skills | See `remotion-license` skill. Remotion is free for individuals and small teams; larger companies need a license. |
| `remotion-shorts-skill` | https://github.com/social-media-skills/remotion-shorts-skill | MIT (`licenses/`) |
| `screenwriting`, `screenwriting-beats`, `-character`, `-export`, `-ingest`, `-lint`, `-reimagine`, `-refactor` | https://github.com/e06084/claude-screenwriting | MIT (`licenses/`) |
| `sw-workflow`, `sw-story-structure`, `sw-scene-craft`, `sw-dialogue`, `sw-character-conflict`, `sw-premise-theme`, `sw-genre-anatomy`, `sw-format-adaptation`, `sw-chinese-opera-qupai`, `sw-chinese-opera-qupai-cases`, `sw-chinese-opera-banqiang`, `sw-chinese-opera-banqiang-cases`, `sw-japanese-screenwriting`, `ozu-screenplay-style`, `sw-korean-french-screenwriting` | https://github.com/jtydhr88/screenwriting-skills (subset) | MIT (`licenses/`) |
