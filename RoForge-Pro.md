# RoForge Pro

RoForge is **open-core**: the agent, all 25 `forge_*` Studio tools, and the
Pro *entitlement check* are MIT. **RoForge Pro** is a one-time Robux game
pass (~999 R$) that raises limits and enables advanced features. No account
with us, no subscription — ownership is checked **inside Studio** via
`MarketplaceService`.

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Export depth (`forge_export` / `forge_tree`) | 6 | 10 |
| Import size (`forge_import`) | 500 nodes | 2,500 nodes |
| Viewport captures | up to 1280×720 | up to 1920×1080 |
| Cloud snapshots · team workspaces · hosted MCP relay | — | on (closed-source components) |

## Check your status

```bash
roforge pro
```

Attaches to a running `roforge studio` bridge (or starts a short-lived one)
and prints: Free/Pro, which pass the Studio user owns, and the active limits.
The plugin dock also shows a FREE/PRO badge.

## Getting Pro

1. **RoForge HQ** — the purchase experience (starter place in `hq/`, with a
   step-by-step README). The maintainer creates the pass; users buy the
   **RoForge Pro** game pass (999 R$, one-time) there.
2. The bridge plugin needs the pass id to check ownership: paste
   **Pro Game Pass ID** into the plugin dock → Save. (The **Pro Dev Product
   ID** field remains for a future team/subscription product.)
3. Your Studio session detects ownership automatically (60s cache).

No refund-friendly surprises: Pro is a personal, non-transferable *use*
right — it does not grant the Pro source code.

## Open-core boundary

A file is MIT unless its first line is marked:

```lua
-- RoForge Pro (closed-source component) — see LICENSE-PRO.md
```

The **seams** (limits, feature flags, `forge_pro`) stay MIT so free builds
keep working; the closed Pro implementations are simply inactive for
non-Pro sessions. Terms: [`LICENSE-PRO.md`](https://github.com/hacvilke/roforge/blob/main/LICENSE-PRO.md) ·
plan + pricing rationale: [`docs/MONETIZATION.md`](https://github.com/hacvilke/roforge/blob/main/docs/MONETIZATION.md).

## Building Pro features

The limits/flags table lives in one place —
`studio-bridge/src/Root/Bridge/Pro.lua` (`LIMITS` + feature flags). New Pro
features plug in there and are gated by `Pro.isPro()`. See
[Development](Development) for the test setup.
