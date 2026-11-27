# Mod architecture (Minecraft 26.3)

Folder: `mod/mc26.3`. Minecraft 26.x is unobfuscated, so no mappings are needed.

## Entry points

`fabric.mod.json` starts four client entry points in one jar:

| Class | Module |
| --- | --- |
| `eu.deusmp.deucore.DeuCore` | Core, interface, mod menu |
| `de.erik.glasshud.GlassHudClient` | HUD |
| `de.erik.discordglass.DiscordGlassClient` | Discord |
| `de.erik.glassscout.GlassScoutClient` | Scout |

## Core (`eu.deusmp.deucore`)

| Class or package | Responsibility |
| --- | --- |
| `DeuConfig` | `config/deucore.json` |
| `Features` | All cards of the mod menu with their settings |
| `GlassMods` | Connects the modules to the menu through reflection on their config classes |
| `DeuRender`, `Fx`, `screen/Ui` | Drawing helpers, rounded shapes, font and icons |
| `HudStyle` | Shared size, background and transparency |
| `Theme` | Recolors the DeuClient greens while drawing |
| `Tr` | Translation (the German text is the key) |
| `Zoom`, `Crosshair` | Client features |
| `cosmetics/` | Capes, wing models (`.bbmodel` loaded at runtime), elytra animations |
| `net/` | Plugin channels |
| `screen/` | Main menu, mod menu, HUD move screen, crosshair editor, feature settings, player preview |
| `mixin/` | All mixins |

Most mixins start with a short comment saying what they change; the list is in `src/main/resources/deucore.mixins.json`.

## Conventions

- Draw theme colored things in the base green: `Theme` rotates hues in that range to the chosen color
- Use the helpers in `Ui` and `DeuRender` instead of vanilla widgets
- `Fx.icon` draws icons 3 units larger than the given size
- The UI font exists once per pixel scale (`assets/deucore/font/ui_x*.json`)
- Check layouts at GUI scale 2 and at least one other scale
- New texts need an entry in `Tr`

## Wing models

Six `.bbmodel` files in `assets/deucore/models/wings`, loaded by `WingModel`. Only the right wing is modeled; the left one is mirrored. Group names control the animation. Rules: [`tools/wings/SPEC.md`](https://github.com/EmilDeuOfficial/DeuClient/blob/main/tools/wings/SPEC.md).

## Network

`DeuNetwork` defines plugin channels for cosmetic sync. Strings are VarInt length plus UTF-8, a UUID is two longs.

| Channel | Direction | Content |
| --- | --- | --- |
| `deucore:hello` | client to server | client version, cape, wings |
| `deucore:user` | server to client | player UUID, cape, wings |
| `deucore:remove` | server to client | player UUID |

The server side is not part of this repository. `CustomCapes` additionally handles cape images received from a server.

## Launcher to game

The launcher passes `-Ddeuclient.data` (data folder), `-Ddeuclient.skin` (skin URL) and `-Ddeuclient.theme` (theme color).

## Minecraft 1.21.4

`mod/mc1.21.4` is a separate, smaller mod with Yarn mappings: design, buttons, loading screen and main menu.
