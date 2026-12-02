# DeuCore mod

DeuCore is the client side mod. Everything below is available on the versions marked "Full".

| Minecraft | DeuCore |
| --- | --- |
| 26.1, 26.1.1, 26.1.2, 26.2, 26.3 | Full |
| 1.21 to 1.21.11 | Full |
| Other versions | Not available yet; the launcher still starts them with Fabric |

DeuCore changes what you see and how your own client behaves. It has no cheats.

## Interface

- Own main menu with server sidebar and profile
- Loading screens with the DeuClient logo
- Flat, rounded buttons, sliders, checkboxes, text fields, tabs and tooltips
- Redesigned pause menu, world and server list, advancement window and friends panels
- Smooth UI font (Inter)
- Fullscreen is always borderless
- Rounded world and server icons

## Mod menu (Right Shift)

Opens from the game, the main menu or the pause menu.

- Tabs: Mod menu, Capes, Wings, HUD, Theme color, Options
- Categories, favorites and search
- Every feature is a card with an on/off switch and a settings page

## Client features

| Feature | Description |
| --- | --- |
| F3 name | "DeuClient" and your player name on the F3 screen |
| Own name tag | Shows your own name above your head in third person (F5) |
| Theme color | Same as launcher, Green, Blue, Violet, Red, Orange, Yellow, Pink, Turquoise, White or a custom hue |
| Name icon | DeuClient icon next to names of known DeuClient players (above the head and in the player list) |
| Online sync | DeuClient players see each other's name icon, wings and capes on every server. Off: nothing is sent, your entry is deleted. See [Shop and cosmetics](Shop-and-Cosmetics#who-can-see-them) |
| Fullbright | Everything is bright, toggled with **G** (or another key). No night vision effect or icon |
| NoFog | Removes distance and weather fog; under water and in lava only if switched on. Many servers forbid seeing in lava |
| Low Fire | The fire in front of your eyes sits lower while you burn (three levels) |
| Low Shield | The shield in your hand sits lower, also while blocking (three levels) |
| Tab ping | The ping of every player as a number in the player list. Your own ping is measured every 10 seconds, the others come from the server |
| Zoom | Hold **C** (or V, X, Z, B, Alt). Levels 2x, 4x, 6x, 10x, the mouse wheel zooms further, optional smooth transition, mouse sensitivity follows the zoom |
| Crosshair | Cross, dot, cross with dot, circle, arrow or your own 11x11 shape; preset or custom color |
| Item Physics | Dropped items lie on the ground instead of floating: flat items lie flat, blocks stand still with a random facing, items tumble in air and water. Spin speed in the air (off, slow, normal, fast) and flat items lie flat can be changed. Visual only, on by default |

## Look

The recipe book, the experience bar and the level number use the client design and follow the theme color.

## Modules

- [HUD](HUD)
- [Discord](Discord)
- [Scout](Scout)

HUD elements, Scout and Discord share the same appearance settings: **size** (50 to 300 %), **background** (off, dark, black) and **transparency** (0 to 90 %).

## Language

German if Minecraft is set to German, otherwise English.

## Config file

`config/deucore.json` in the modpack folder. The menu changes it for you. Some options are only in the file, for example `customTitleScreen`, `customLoadingScreen`, `customButtons`, `customBackground`, `customPauseMenu`, `customWindowTitle`, `particles` and `panoramaBackground`.
