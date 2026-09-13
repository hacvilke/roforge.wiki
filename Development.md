# Development

Contributions welcome! RoForge is **local-first by design**: zero runtime
npm dependencies in the CLI, no backend, tiny Luau plugin. Keep it that way.
Full checklist + conventions live in [`CONTRIBUTING.md`](https://github.com/hacvilke/roforge/blob/main/CONTRIBUTING.md).

## Toolchain

- **Node 20+** (the CLI is plain ESM, no deps)
- **luau 0.738** + **rojo 7.7.0** for plugin work
  ([luau releases](https://github.com/luau-lang/luau/releases/tag/v0.738) ·
  [rojo releases](https://github.com/rojo-rbx/rojo/releases/tag/v7.7.0))

## The CI battery (run before pushing)

From the repo root:

```sh
# 1. CLI tests (114: agent loops, providers, bridge, TUI, pro, plugins, install)
(cd cli && npm test)

# 2. Offline end-to-end demo
(cd cli && node demo/e2e-demo.mjs)

# 3. Luau syntax gate — no SyntaxError allowed in any .lua
#    (use the luau-analyze BINARY; `luau --analyze` is not a real flag)
luau-analyze <each file in studio-bridge/src client/src hq/src>

# 4. Pro entitlement + ProModuleLoader seam (60 checks, standalone luau, no Roblox)
(cd studio-bridge && node test/validate_pro.mjs ../bin/luau)

# 5. PNG / DEFLATE validators (pixel-verified / byte-exact vs node:zlib)
(cd studio-bridge && node test/validate_png.mjs ../bin/luau && node test/validate_deflate.mjs ../bin/luau)

# 6. Rebuild artifacts (commit the results — npm package mirrors cli/dist)
rojo build -o studio-bridge/dist/RoForgeBridge.rbxm studio-bridge/default.project.json
rojo build -o client/dist/RoForge.rbxm client/default.project.json
rojo build -o hq/dist/RoForgeHQ.rbxm hq/default.project.json
```

> A test enforces that `cli/dist/*.rbxm` (shipped in the npm package) is
> **byte-identical** to the repo build — re-copy after any plugin rebuild.

## Repo map

| Dir | What | License |
|---|---|---|
| `cli/` | the agent: CLI, TUI, providers, bridge, MCP | MIT |
| `studio-bridge/` | the Studio plugin (Luau) + `Pro.lua` entitlement core | MIT |
| `hq/` | the RoForge HQ experience (where Pro is bought) | MIT |
| `client/` | original in-Studio chat plugin (standalone) | MIT |
| `server/` | optional v0.1 hosted backend (not required) | Apache-2.0 |

## Luau gotchas (learned the hard way)

- **No chained colon calls**: `a:b:c(x)` is a *SyntaxError*. Use `a.b:c(x)`.
- The standalone `luau` CLI has no `io` / `load` / `readfile`, and **globals
  set in the main chunk are invisible to required modules**. Roblox-globals
  must come from a module-local, injectable source — see `Pro.lua`
  (`Pro.setEnv` / `Pro.resetEnv`) for the testable pattern.
- `luau-analyze` hinting `Unknown global 'game'` in plugin code is expected
  outside Studio; CI fails only on `SyntaxError`.

## Conventions

- **Approval gates**: any tool that mutates Studio state goes in the
  `DESTRUCTIVE` set in `cli/src/tools/studio.js`. Read-only tools
  (e.g. `forge_pro`) must NOT be gated.
- **Limits are data**: free/Pro limits live in one table in `Pro.lua` —
  don't scatter magic numbers.
- **Tests use the real server**: bridge tests spin up a real `BridgeServer`
  on port 0 + a raw-HTTP fake plugin (`cli/test/bridge.test.js`).
- Commits: imperative subject, small diffs, run the full battery first.

## First issue

Look for issues labeled `good first issue` or `help wanted` — or open one and
a maintainer will shape it.
