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
- Scrollbars can be dragged; a click beside the handle jumps there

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

## Dark mode

The inventory, chests, furnaces, the creative inventory, all other containers and the hotbar use the dark DeuClient design with round corners. Borders, the selected hotbar slot and progress arrows follow your theme color.

Dark mode is on by default. Switch it off or on with the **Dark mode** card in the mod menu; the game reloads its textures for a moment.

The gear on the card chooses the **hotbar** style: **Tiles** (single tiles, default), **Bar** (one solid bar with dividers), **Minimal** (a faint bar without slots) or **Mod menu** (slots like the cards of the mod menu, the chosen one filled with your theme color). The new style appears when you leave the settings.

It recolors the graphics of the Minecraft version you are playing, so it needs no resource pack. Server menus with their own container graphics stay as the server made them.

## Light overlay

Press **F7** (or F9, H, J, K, N, B, R) to mark every floor around you with a cross:

| Color | Meaning |
| --- | --- |
| Red | Monsters can spawn here at any time |
| Yellow | Monsters can spawn here at night (lit only by the sky) |
| Green | Nothing spawns here (lit, or a block monsters cannot spawn on) |

The overlay uses the game's own spawn rules: the block below, enough room, block light, Nether light limits and mushroom fields. Range (8, 16, 24 or 32 blocks) and the green crosses can be changed. Off by default.

## Mouse Tweaks

DeuClient's own version of the behaviour of the mod [Mouse Tweaks](https://modrinth.com/mod/mouse-tweaks) by YaLTeR. In every inventory:

| Action | Result |
| --- | --- |
| Hold the right button with a stack and drag | One item into every slot you touch, again when you come back |
| Pick up a stack with the left button and keep dragging | Collects matching stacks; with Shift they are moved to the other inventory |
| Hold Shift and the left button and drag | Moves every stack you touch |
| Mouse wheel over a slot | Down pushes single items to the other inventory, up pulls them back; over a crafting result it crafts |

Every action can be switched off. Wheel direction (normal, inverted, position aware), search order and amount per notch can be changed. If the original Mouse Tweaks mod is installed, this feature stays off.

## Inventory Tweaks

- **Refill the hand:** when the stack in your hand or off hand is used up, a matching one moves in from the inventory: blocks and items, food and potions (the empty bowl or bottle goes into the inventory), and a spare tool of the same kind when one breaks. Optionally any other food if you run out. Nothing is refilled after throwing items away, and totems are never refilled, because many servers forbid that
- **Sorting:** sorts the main inventory (the hotbar stays) or the open chest, barrel, ender chest, shulker box, dispenser or hopper. Matching stacks are merged first. Not in creative mode

### Sort buttons

Three small buttons sit above the container and above your own inventory:

| Button | Result |
| --- | --- |
| Sort | Everything one after another |
| Sort in columns | Every kind of item starts a new column, as long as there is room |
| Sort in rows | Every kind of item starts a new row, as long as there is room |

A middle click on a slot sorts that area too.

### Sort settings

In the mod menu, tab **Sort** of Inventory Tweaks:

| Setting | Options |
| --- | --- |
| Sort by | Category (the order of the creative inventory), Name, Amount, ID |
| Reverse order | on, off |
| Show sort buttons | on, off |
| Sort with the middle mouse button | on, off |
| Middle button layout | Continuous, In rows, In columns |

Some server menus look like a chest, so the buttons appear there too. Switch **Show sort buttons** off if you do not want that.

If Inventory Profiles Next is installed, this feature stays off.

## Look

The recipe book, the experience bar and the level number use the client design and follow the theme color. The button that opens the recipe book shows the book of Minecraft, tinted in your theme color.

## Modules

- [HUD](HUD)
- [Discord](Discord)
- [Scout](Scout)

HUD elements, Scout and Discord share the same appearance settings: **size** (50 to 300 %), **background** (off, dark, black) and **transparency** (0 to 90 %).

## Language

German if Minecraft is set to German, otherwise English.

## Config file

`config/deucore.json` in the modpack folder. The menu changes it for you. Some options are only in the file, for example `customTitleScreen`, `customLoadingScreen`, `customButtons`, `customBackground`, `customPauseMenu`, `customWindowTitle`, `particles` and `panoramaBackground`.
