# Roadmap

RoForge is pre-1.0; the order below reflects what the maintainer is
prioritizing. Open an issue (or a PR!) to push something up — especially
`good first issue` candidates.

## Shipped (recent)

- **Pro pass-gate** (0.3.3): free/Pro limits enforced in the plugin,
  `forge_pro` + `roforge pro`, HQ starter place — the open-core monetization
  core. See [RoForge Pro](RoForge-Pro).
- **One-command plugin install** (0.3.4): `roforge install-plugin`, plugin
  bundled in the npm package, TUI shows the bridge token.
- 25 `forge_*` Studio tools (incl. vision, checkpoints/undo,
  export/import, diff), 5 model providers with free-tier auto-routing,
  pixel-verified PNG + multi-block DEFLATE, Claude-Code-grade TUI.

## Next

1. **Closed-source Pro components** — the feature implementations behind the
   `Pro.feature` flags (cloud snapshots, team workspaces, hosted MCP relay).
   Shipped as a closed ModuleScript the plugin `require`s when Pro is active;
   the MIT seams stay open. Terms: `LICENSE-PRO.md`.
2. **Account-side launch** (maintainer's Roblox account): publish the
   RoForge HQ experience, the 499 R$ game pass + 199 R$/month dev product,
   and the plugin to the Roblox marketplace. `roforge pro` flips to real
   entitlements the moment the ids are wired.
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
- Destructive Studio tools stay behind the approval gate.

## Where to help

- [`CONTRIBUTING.md`](https://github.com/hacvilke/roforge/blob/main/CONTRIBUTING.md) — checklist + conventions
- [`Development`](Development) — toolchain + test battery
- Issues labeled `good first issue` / `help wanted`
- Pro/monetization ideas: feature-request template → mark "Pro"
