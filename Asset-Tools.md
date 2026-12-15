# Asset tools

All scripts are in `tools/` and run with Node from the repository root.

| Script | Creates |
| --- | --- |
| `generate-icons.cjs` | App icon, ICO and installer images from `img/` |
| `generate-mod-assets.cjs` | In-game logo, emblem, window icons and the name icon |
| `generate-cosmetics.cjs` | Cape textures and the name glyph |
| `generate-ingame-ui.cjs` | UI fonts, line icons and shop assets |
| `generate-mod-icons.cjs` | Mod menu card icons from `img/*.svg` |
| `generate-recipe-book.cjs` | Recipe book textures in the client design |
| `generate-advancement-window.cjs` | Advancement window and its tooltip boxes in the client design |
| `generate-xp-bar.cjs` | Experience bar textures |
| `capes.cjs` | Capes (drawn as SVG), previews and Blockbench view files in `tools/capes/` |
| `shop-assets.cjs` | Copies cosmetics from the mod to `public/cosmetics` for the launcher shop |
| `pack-icons.cjs` | Modpack icons as Blockbench models and their pictures for the launcher |
| `embed-mod.cjs` | Copies the built jars to `resources/mods` |
| `release.cjs` | GitHub release |

`npm run icons` runs the first four.

## Capes

```powershell
node tools\capes.cjs
```

```powershell
node tools\shop-assets.cjs
```

A new cape or collection must be added to `Cosmetics` in the mod, to `assets/deucore/cosmetics.json` and to `COLLECTIONS` in `src/pages/Shop.tsx`.

## Wings

| Script | Purpose |
| --- | --- |
| `wings/<id>.cjs` | Model and texture of one style |
| `wings/postprocess.cjs`, `postprocess2.cjs`, `postprocess3.cjs` | Corrections, run in this order after a generator |
| `wings/animations.cjs` | Elytra flight animations, written into the models |
| `wings/pairs.cjs` | View files with both wings (`wings/paare/`) |

**Careful:** the generators and `animations.cjs` overwrite manual Blockbench edits. Commit your model before running them and check the diff.

## Modpack icons

The built-in modpack icons are renderings of Blockbench models. The script writes the models to `tools/pack-icons/` and renders them to `src/assets/pack-icons/` (256 x 256, transparent, centered):

```powershell
node tools\pack-icons.cjs
```

After editing a model in Blockbench, only render it again:

```powershell
node tools\pack-icons.cjs --render
```

**Careful:** without `--render` the script overwrites manual Blockbench edits.

Rendering uses bb-render from the Blockbench MCP server (`blockbench-mcp`, Node 23.6 or newer), which installs it with its first render to `%LOCALAPPDATA%\blockbench-mcp-headless\render`. If it is somewhere else, set `BB_RENDER` to the path of its `cli.mjs`. The pictures are committed, so a normal build does not need the renderer.

A new icon needs a builder function with entries in `ICONS` and `FILL` (and in `ISO` for a block seen from the corner), plus its key in `ICON_KEYS` in `src/components/InstanceIcon.tsx`. The pictures keep their colors; the tile behind them follows the theme color.

## Installer

The installer is built by Tauri from a custom NSIS template: `src-tauri/nsis/installer.nsi` is the template, `src-tauri/nsis/theme.nsh` holds the dark theme, the green checkboxes and the clean-up of an old Electron installation. The images come from `img/installer-*.svg` through `generate-icons.cjs`. To see its pages without installing, compile a small mock NSIS script that includes `theme.nsh` with the cached `makensis.exe` (`%LOCALAPPDATA%\tauri\NSIS-3.13`).
