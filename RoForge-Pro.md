# RoForge Pro

RoForge is **open-core**: the agent, all 29 `forge_*` Studio tools, the Pro
*entitlement check*, and the Pro *seams* are MIT. **RoForge Pro** is a
one-time Robux game pass (~999 R$) that raises limits and enables the three
advanced features. No account with us, no subscription — ownership is checked
**inside Studio** via `MarketplaceService`.

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Export depth (`forge_export` / `forge_tree`) | 6 | 10 |
| Import size (`forge_import`) | 500 nodes | 2,500 nodes |
| Viewport captures | up to 1280×720 | up to 1920×1080 |
| Cloud snapshots (`forge_cloud_snapshot` / `forge_cloud_restore`) | — | on |
| Team workspaces (`forge_team_share`) | — | on |
| Hosted MCP relay | — | on |

## How the Pro features work

The feature implementations are **closed-source** and live in the private
companion repo `hacvilke/roforge-pro` (not published). The open plugin loads
them through the MIT **`ProModuleLoader`**:

1. The closed `RoForgeProModule` ModuleScript is installed either bundled in
   the plugin (Pro builds) or dropped into `ReplicatedStorage` (in-place).
2. The loader validates its contract (11 functions) and hands it to four
   open tools: `forge_pro_features` (status), `forge_cloud_snapshot`,
   `forge_cloud_restore`, `forge_team_share`.
3. Without the module, those tools return a clean "Pro component not
   installed" result — nothing errors, and free builds are unaffected.

The closed module is **local-first**: snapshots and team refs are stored in
`ReplicatedStorage/RoForgeProStore` inside the place (teammates see them via
replication). Setting `backendUrl` in the module's SETTINGS block adds
mirroring through a hosted backend and enables the relay.

## Check your status

```bash
roforge pro
```

Attaches to a running `roforge studio` bridge (or starts a short-lived one)
and prints: Free/Pro, which pass the Studio user owns, and the active limits.
The plugin dock also shows a FREE/PRO badge, and `forge_pro_features`
reports the closed component's state to the agent.

## Getting Pro

1. **RoForge HQ** — the purchase experience (starter place in `hq/`). The
   maintainer creates the pass; users buy the **RoForge Pro** game pass
   (999 R$, one-time) there.
2. Entitlement ids: paste the **Pro Game Pass ID** into the plugin dock →
   Save (open entitlement check). The **Pro Dev Product ID** field remains
   for a future team/subscription product. The closed module carries the
   same ids in its `SETTINGS` block.
3. Your Studio session detects ownership automatically (60s cache).

No refund-friendly surprises: Pro is a personal, non-transferable *use*
right — it does not grant the Pro source code.

## Open-core boundary

This public repo contains only MIT code. The closed Pro implementation ships
from the private companion repo as a built ModuleScript; if a file is ever
marked at its top with:

```lua
-- RoForge Pro (closed-source component) — see LICENSE-PRO.md
```

its terms are `LICENSE-PRO.md`. The **seams** (limits, feature flags,
`forge_pro`, `ProModuleLoader`, the four Pro tools) stay MIT so free builds
keep working; the closed Pro implementations are simply inactive for
non-Pro sessions.
