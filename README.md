# Ghosty Studio agent skills

Skills in the [Agent Skills](https://agentskills.io) format for coding agents (Claude Code, Cursor,
Codex, Copilot…). Install one or all:

```bash
npx skills add blissito/ghosty-skills
# or straight from the site (same skills, discovered via /.well-known/agent-skills):
npx skills add https://ghosty.studio
```

| Skill | What for |
|---|---|
| `ghosty-agent` | configure, test and chat with a Ghosty Studio agent with the `ghosty` CLI (its REST API as a fallback): identity, model, files, skills, MCP servers, databases, demos |
| `ghosty-docs` | read the Ghosty docs from an agent: markdown pages, `llms.txt`, the docs MCP server |
| `ghosty-acp` | connect Zed, VS Code, JetBrains or Neovim to the agent over ACP |
| `ghosty-recipe` | write or review an agent recipe (`.recipe.yaml`) to upload in the creator |
| `ghosty-factory` | prepare a repo for the Ghosty Software Factory: `AGENTS.md`, the `docs/agents/` knowledge base, `.ghosty/factory.md` (agent and model per role) |
| `ghosty-browser` | drive the user's own Chrome (their open sessions) through the Ghosty for Chrome extension: setup, the `bt_` token, `/api/browser/call` and how to click without stale refs |
| `yivi-prompts` | write a great prompt for Yivi, the Ghosty Video agent (video.ghosty.studio): brief, change request or bug report. In Spanish. The source lives in the Ghosty Video repo (`skills/yivi-prompts/`); do not edit it here |

This directory is mirrored from `public/skills/` in
[blissito/ghosty-studio](https://github.com/blissito/ghosty-studio). Docs: https://www.ghosty.studio/docs/configurar
