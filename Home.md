# RoForge — Wiki

**A local Claude-Code-style AI agent for Roblox Studio.** Runs on your machine,
talks to Studio, uses **your own API key** (BYOK), zero backend in the core.
Open source (MIT), with a [Robux-funded Pro tier](RoForge-Pro).

## Start here

- [Getting Started](Getting-Started) — install + first session in 3 minutes
- [Connecting to Studio](Connecting-to-Studio) — the two ways (MCP / bridge plugin), tokens, troubleshooting
- [RoForge Pro](RoForge-Pro) — free vs Pro, where to buy, the open-core boundary
- [Plugins](Plugins) — the strict declarative (JSON-only) plugin system
- [Development](Development) — contributing, test battery, Luau gotchas
- [Roadmap](Roadmap) — what's next

## Key links

| | |
|---|---|
| Repo | https://github.com/hacvilke/roforge |
| npm | https://www.npmjs.com/package/roforge-cli |
| Docs | `docs/` in the repo — ARCHITECTURE · BRIDGE · CLI · TOOL_SPEC · SECURITY · MONETIZATION |
| Contributing | `CONTRIBUTING.md` (checklist + conventions) |
| Issue templates | bug report / feature request (GitHub's issue buttons) |

## The 30-second tour

```bash
npm i -g roforge-cli                 # zero runtime deps
roforge login --provider gemini      # or groq / openrouter / anthropic / openai
roforge                              # TUI in your project directory
```

- **Project mode**: edit the Rojo project on disk (`project_*` tools), run
  builds, analyze Luau.
- **Studio mode**: connect Studio (MCP or bridge) and inspect/modify the live
  place (`forge_*` tools — tree, scripts, run Luau, screenshots the model can
  see), with approval gates on destructive actions.
- **Free tiers work out of the box**: `roforge providers` shows your keys.
- **Extend it**: drop a JSON file in `plugins/` — declarative-only tools, no
  code fields, so a plugin can't contain malicious intent by construction.
