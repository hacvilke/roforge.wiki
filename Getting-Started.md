# Getting Started

RoForge is a **local** agent: nothing to host, no account for the core, and
your API key only ever goes to the model provider you choose.

## 1. Install

```bash
npm i -g roforge-cli
roforge version
```

Requires **Node ≥ 18.17**. There are **no runtime npm dependencies** — the
package is a small set of ESM files plus two prebuilt Studio plugins.

## 2. Add a model key (BYOK)

```bash
roforge login --provider gemini     # aistudio.google.com — free tier, no card
# or: groq (console.groq.com) · openrouter (openrouter.ai)
# or: anthropic · openai
roforge providers                   # see what's set + the auto-routing order
```

`provider: "auto"` (default) picks the first key you have, **free tiers first**,
at $0 cost. You can pin a model per turn with `--model provider:model`.

## 3. Run it in a project

```bash
cd your-rojo-project
roforge                              # interactive TUI
```

Then, in plain English:

> "summarize the ServerScriptService scripts and flag anything that touches HttpService"

The agent uses `project_tree` / `project_read` / `project_edit` to work on the
files on disk, and can `project_run` builds (`rojo build …`) or
`luau-analyze` to verify.

## 4. Connect Studio (the superpower)

See [Connecting to Studio](Connecting-to-Studio) — two options:

- **Studio's built-in MCP** (recommended, no plugin): Studio → File → Studio
  Settings → Beta Features → enable **MCP Server**. RoForge finds it at
  `http://localhost:3004/mcp` automatically.
- **RoForge Bridge plugin** (more tools, vision, Pro status):
  `roforge install-plugin` → Studio → File → Plugins → paste the token.

## 5. One-shot mode (scripts / CI)

```bash
roforge chat -m "list every instance of a custom class called Vehicle"
```

Streams the answer to stdout, tool trace to stderr.

## Pro (optional)

The free tier is fully functional. **RoForge Pro** raises limits (deeper
exports, bigger imports, 1080p viewport) and unlocks cloud/team features —
see [RoForge Pro](RoForge-Pro). Check status anytime with `roforge pro`.
