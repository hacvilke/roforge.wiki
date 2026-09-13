# Roadmap

RoForge is pre-1.0; the order below reflects what the maintainer is
prioritizing. Open an issue (or a PR!) to push something up — especially
`good first issue` candidates.

## Shipped (recent)

- **Pro feature seams + closed Pro module** (0.3.6): the MIT
  `ProModuleLoader` and four open tools (`forge_pro_features`,
  `forge_cloud_snapshot`, `forge_cloud_restore`, `forge_team_share`) load the
  closed Pro ModuleScript from the private companion repo — cloud snapshots,
  team workspaces, and the hosted MCP relay are real and local-first.
  Terms: `LICENSE-PRO.md`. See [RoForge Pro](RoForge-Pro).
- **Strict declarative plugin system** (0.3.6): JSON-only plugins in
  `plugins/` — no code fields, four allowed actions, approval-gated
  mutations, capped output. A plugin can't contain malicious intent by
  construction. See [Plugins](Plugins).
- **One-time 999 R$ pass** (0.3.5): Pro is a single one-time purchase; the
  repeatable dev product is retired.
- **Pro pass-gate** (0.3.3): free/Pro limits enforced in the plugin,
  `forge_pro` + `roforge pro`, HQ starter place — the open-core monetization
  core.
- **One-command plugin install** (0.3.4): `roforge install-plugin`, plugin
  bundled in the npm package, TUI shows the bridge token.
- 29 `forge_*` Studio tools (incl. vision, checkpoints/undo, export/import,
  diff, Pro seams), 5 model providers with free-tier auto-routing,
  pixel-verified PNG + multi-block DEFLATE, Claude-Code-grade TUI.

## Next

1. **Account-side launch** (maintainer's Roblox account): publish the
   RoForge HQ experience, the 999 R$ one-time game pass, and the plugin to
   the Roblox marketplace. `roforge pro` flips to real entitlements the
   moment the pass id is wired.
2. **Hosted Pro backend deployment** — the `backendUrl` mirror + relay
   endpoints (the server code exists; it needs a home).
3. **Deflate speed tuning** — chain/window tuning for large viewport frames
   (~1.3s per 2.36 MB frame today).
4. **More tools (on request)** — camera/frame capture options, rename/move
   utilities, `forge_import` from a hosted URL.
5. **Team plan** — when studios show up: Stripe-based team billing on the
   hosted backend (Robux can't do B2B invoicing). The npm package stays free
   forever — it's the top of the funnel.

## Invariants (won't change)

- Your API key goes **only** to the model provider you configure.
- The bridge stays loopback-only + token-gated; MCP stays local.
- CLI + server stay **zero** npm runtime dependencies.
- Destructive Studio tools (and mutating plugin actions) stay behind the
  approval gate.
- Plugins stay declarative-only — no code fields, ever.

## Where to help

- [`CONTRIBUTING.md`](https://github.com/hacvilke/roforge/blob/main/CONTRIBUTING.md) — checklist + conventions
- [`Development`](Development) — toolchain + test battery
- [`Plugins`](Plugins) — writing a declarative plugin
- Issues labeled `good first issue` / `help wanted`
- Pro/monetization ideas: feature-request template → mark "Pro"
