# Connecting to Studio

RoForge reaches Studio two ways. Both are local-only.

## Option 1 — Studio's built-in MCP (recommended, zero install)

1. In Studio: **File → Studio Settings → Beta Features → enable "MCP Server"**.
   It listens on `http://localhost:3004/mcp`.
2. That's it — RoForge detects it automatically. In the TUI, `/studio` shows
   `● studio MCP (built-in): N tools`.
3. These tools carry the `studio_` prefix (e.g. `studio_get_place_url`,
   `studio_run_script`, and vision/screenshot tools the model can **see**).

Best for: quick edits, running scripts, reading the place.

## Option 2 — RoForge Bridge plugin (full toolset + vision + Pro status)

The bridge plugin polls a tiny local HTTP server (`127.0.0.1:8790`) that
`roforge` runs. It exposes the `forge_*` tools — tree, read/write scripts,
run Luau, **viewport screenshots**, checkpoints/undo, export/import, and
`forge_pro`.

### Install (the plugin is NOT in the Roblox Toolbox)

```bash
roforge install-plugin          # copies the bundled .rbxm into Studio's plugins folder
```

| OS | Plugins folder |
|---|---|
| Windows | `%LOCALAPPDATA%\Roblox\Plugins` |
| macOS | `~/Documents/Roblox/Plugins` |
| Linux | `~/.local/share/Roblox/Plugins` |

`roforge install-plugin --list` prints the target dir. From a git clone you
can instead use Studio → **File → Plugins → Manage Plugins → Install File…**
with `studio-bridge/dist/RoForgeBridge.rbxm` (prebuilt, committed).

### Connect (paste the token)

1. Start the bridge: `roforge studio` (prints the token) — or just run the
   TUI, whose status line shows the token while waiting (v0.3.4+).
2. In Studio: **File → Plugins → RoForge Bridge** → paste the token → **Save**.
3. The status flips to `● bridge plugin: connected`.

The token is a local secret persisted in `~/.roforge/config.json`; override it
per-run with the `ROFORGE_BRIDGE_TOKEN` env var.

## Verifying

```text
/studio        # in the TUI — shows MCP + bridge status
roforge pro    # if the bridge is up: also prints your Free/Pro license
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `studio MCP: not reachable @ :3004` | The beta isn't enabled, or Studio just restarted — re-check File → Studio Settings → Beta Features. |
| `bridge plugin: waiting for Studio` | Plugin not installed/enabled, or wrong token. Confirm `RoForgeBridge.rbxm` is in the plugins folder and the token matches. |
| `ERROR: Studio bridge is not connected` | Same as above — the tool fired before the plugin polled. Give it a second, or check the token. |
| Port 8790 busy | `ROFORGE_BRIDGE_PORT=9000 roforge …` (and the plugin uses whatever port the bridge reports). |
| Firewall / AV blocking localhost | Allow `node` on loopback; the bridge binds `127.0.0.1` only. |

## Security notes

- The bridge binds **loopback only** and every job call is `Bearer`-token
  gated (16 MB result cap).
- The TUI gates **destructive** `forge_*` tools behind an approval prompt
  (`/yolo` to auto-approve, with care).
- Full model: [`docs/SECURITY.md`](https://github.com/hacvilke/roforge/blob/main/docs/SECURITY.md).
