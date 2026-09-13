# Plugins (strict declarative system)

A plugin is a **JSON file**. That is the whole trust model.

Put `*.json` in `<project>/plugins/` (project-local) or
`~/.roforge/plugins/` (user-wide) and start the TUI — the status line shows
each loaded plugin, and its tools appear in the tool list. `ROFORGE_PLUGINS_DIR`
overrides for testing; `cfg.plugins.enabled = false` disables the tier.

## Why JSON only

The validator is a **strict allowlist**: any key that is not explicitly
permitted, at any depth, rejects the plugin. There is no `code` field, no
handler, no eval, no template engine, no variable expansion from the
environment. A plugin therefore **cannot contain malicious intent by
construction** — it can only ask the CLI to do one of four declared things.

## The four actions

| action | does | restrictions |
|---|---|---|
| `http` | one HTTPS request | public host only (localhost / RFC1918 / `*.local` rejected at load time), port 443, GET/POST/PUT, literal headers |
| `command` | run one allowlisted binary | default allowlist: `roforge` only; argv array (no shell); 30 s timeout |
| `read-file` | read one project file | fixed relative path in the manifest, no `..`, inside the project root, ≤ 1 MB |
| `transform` | fill a template with args | `{{arg}}` placeholders for declared args only |

Guarantees the CLI enforces (not the plugin author):

- **No secrets reach plugins.** No API keys, no environment, no tokens — the
  only substitution is `{{argname}}` for the tool's own declared args.
- **Mutations are approval-gated.** `http` POST/PUT and `command` always
  prompt (`y` / `n` / `always`).
- **Outputs are capped.** Per-tool `output_max_chars` (default 8,000), hard
  ceiling 65,536 — larger output is truncated with a note.
- **Rejection is loud.** Bad manifests don't load; the TUI status line and
  the agent's system prompt list the file + exact reason.

## Example

`cli/examples/plugins/game-stats.json` ships in the repo:

```json
{
  "name": "game-stats",
  "version": "1.0.0",
  "description": "Look up Roblox game stats from a public https API.",
  "tools": [
    {
      "name": "game_info",
      "description": "Fetch basic public info for a Roblox game id.",
      "input_schema": {
        "type": "object",
        "properties": {
          "game_id": { "type": "integer", "description": "Roblox game/universe id" }
        },
        "required": ["game_id"],
        "additionalProperties": false
      },
      "action": {
        "type": "http",
        "method": "GET",
        "url": "https://games.roblox.com/v1/games",
        "query": { "universeIds": "{{game_id}}" },
        "output_max_chars": 4000
      }
    }
  ]
}
```

Rules the validator enforces: exactly `name`/`version`/`description`/`tools`
at the top level (code-shaped key names are rejected by name),
`forge_*` tool names are reserved, `input_schema` must set
`additionalProperties: false`, 1–50 tools per plugin, no duplicate tool
names across plugins, and `{{...}}` may only reference declared args
(`{{env:X}}` and friends are rejected).

## What a plugin cannot do

- run arbitrary binaries (only the allowlist)
- reach localhost or private networks over http
- read files outside the project root
- read environment variables or any CLI key
- execute any kind of code (there is no field for it)
- bypass approval on mutating actions

That list is the whole security model, and it holds by construction.
