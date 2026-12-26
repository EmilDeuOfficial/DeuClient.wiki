# DeuCore mod

DeuCore is the client side mod. Everything below is available on the versions marked "Full".

| Minecraft | DeuCore |
| --- | --- |
| 26.1, 26.1.1, 26.1.2, 26.2, 26.3, 26.4 | Full |
| 1.21 to 1.21.11 | Full |
| Other versions | Not available yet; the launcher still starts them with Fabric |

DeuCore changes what you see and how your own client behaves. It has no cheats.

## Interface

- Own main menu with the server bar on the left, profile and quick buttons at the top and a cosmetics card; buttons added by other mods (for example replay or mod list buttons) are shown there in the same style
- Menus are drawn finer than with Minecraft's "Auto" GUI scale (1080p: factor 2, 1440p: factor 3); HUD, inventory and chat keep your setting
- Loading screens with the DeuClient logo
- Flat, rounded buttons, sliders, checkboxes, text fields, tabs and tooltips
- Redesigned pause menu, world and server list, advancement window and friends panels
- Smooth UI font (Inter)
- Fullscreen is always borderless
- Rounded world and server icons

## Mod menu (Right Shift)

Opens from the game, the main menu or the pause menu.

- A floating window with a side bar: Mods, Capes, Wings, Color, HUD, Options and Report; search and favorites at the top, categories at the bottom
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
| Low Fire | The fire in front of your eyes sits lower while you burn (three levels); can also hide it completely |
| Low Shield | The shield in your hand sits lower, also while blocking (three levels); can also hide it completely |
| Tab ping | The ping of every player as a number in the player list. Your own ping is measured every 10 seconds, the others come from the server |
| Zoom | Hold **C** (or V, X, Z, B, Alt). Levels 2x, 4x, 6x, 10x, the mouse wheel zooms further (up to 300x), optional smooth transition, mouse sensitivity follows the zoom |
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

## Minimap

A map of your surroundings in a corner of the screen. Block colors come from the block textures, grass, leaves and water take the color of the biome. The map turns with your view (switch **Lock north up** to keep north on top) and fills from where you stand outwards.

Coordinates, biome and clock sit on a card below the map in the style of the HUD elements (switch **Text below the map**).

Entities are colored dots: players white, animals yellow, monsters orange, items red, everything else purple. While you hold **Tab** they show their heads (setting **Heads**: with Tab, always, never).

Editing a waypoint from the world map keeps the map in the background. Waypoints can have one of eight colors or your own, one of 19 icons in a clean line style (or the first letter) and a shape (rounded, circle, diamond or no background at all), mixed with the hue, saturation and brightness bars or typed as a color code.

| Key | Action |
| --- | --- |
| **M** | World map |
| **B** | New waypoint |
| **U** | Waypoint list |
| **I** / **O** | Zoom in / out |
| **Z** (hold) | Enlarge the minimap |

With [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) installed, its mute key moves once from **M** (the world map) to **K**.

Keys of the client only work exactly as set: with another key held as well (for example **Ctrl + M** instead of **M**) they do nothing. Walking and jumping keys do not count, and while holding the zoom key you may also sneak and sprint.

| Setting tab | Options |
| --- | --- |
| Map | Size, shape (square or round), corner or free position (**Change position**, or drag it in the HUD editor; the mouse wheel changes its size there), zoom, lock north up, compass letters, cave view, chunk grid, slime chunks, biome borders, relief, flowers, cave brightness, fine size |
| Look | Opacity, frame, arrow size and color |
| Trail | On or off, duration, color, width |
| Info | Text below the map on or off, coordinates, biome, clock, real time, facing, block light |
| Radar | Players, monsters, animals, items, everything else, heads, dot size, height range, radar on servers |
| Waypoints | On the minimap, far ones at the edge, badge size, show in the world, range and distance in the world, point on death |

The radar is off on servers until you allow it; check the server rules first. Sneaking and invisible players are never shown. Slime chunks need the world seed and are only available in singleplayer. If Xaero's Minimap is installed, this feature stays off.

## World map

Press **M**. Drag to move, use the wheel to zoom in fine steps (from 0.015x to 128x), **Space** jumps back to you. Loaded mobs and players show as dots, with **Tab** as heads (setting **Show entities**). Right click opens a menu: waypoint here, teleport, copy coordinates; on a waypoint also edit, share in chat, hide and delete. Teleporting needs cheats or the permission on the server. **Share in chat** posts the waypoint; players with DeuClient can click it to put it on their own map. The settings cover opening zoom, wheel zoom, coordinate bar, chunk highlight, background, waypoints, arrow, radar and trail.

The buttons at the bottom open the settings, zoom, the searchable waypoint panel, cave view, other dimensions, trail, chunk grid, biome borders and slime chunks. The trail is a line along the way you just walked and fades after a while (twelve seconds by default). The chunk under the mouse is highlighted. The cave view covers all loaded chunks, shows floors with relief, lava, water and walls, and only the entities near its height. Biome borders appear for land you have explored since this feature exists. Maps are stored per world or server in `config/deucore-map`. If Xaero's World Map is installed, this feature stays off.

## Food HUD

Looks and behaves like [AppleSkin](https://modrinth.com/mod/appleskin) by squeek502 (public domain):

- Saturation as a golden outline on the hunger bar, exhaustion as a pattern behind it
- While you hold food, the hunger, saturation and health it would restore flash on the bars
- Food and saturation values as icons in the item tooltip, optionally only with Shift

On servers the client only learns saturation when hunger or health change, and it does not learn exhaustion at all, so these two are exact in singleplayer only.

## World textures

| Feature | Description |
| --- | --- |
| Better grass | Grass blocks, paths, podzol, mycelium, nylium and snowy grass look on their sides like on top |
| Sky | Own sky color (one color or a rainbow), sunrise and sunset color or off, star brightness and stars in the daytime, cloud color. Night, rain and thunder darken the colors as usual. Clouds cannot be colored in 1.21.11. Skies from resource packs in the OptiFine format (`assets/minecraft/optifine/sky/world0`, `world-1`, `world1` with `sky1.properties` and so on: source, blend, fade times, rotation, axis, weather) are drawn behind the sun and moon, switch with "Sky from resource packs". Works in Minecraft 26.1 to 26.4, not yet in 1.21.11 and older |
| DeuClient font | Menus, chat and overlays use the DeuClient font; signs and server packs with their own default font keep the Minecraft font |
| Graphics | From Minecraft 26.2 the DeuClient sets **Prefer Vulkan** when the setting is on Default; OpenGL stays if you choose it |
| Mod Menu | With [Mod Menu](https://modrinth.com/mod/modmenu) installed, its list uses the DeuClient style: rounded mod pictures, selection frame, gear and expand arrow |
| Spotify | [SpotifyControl](https://github.com/EmilDeuOfficial/SpotifyControl) built in: player, playlists, search, lyrics in the world and listening parties, **Ctrl + M**. Takes the client color (switch **Client color**) and can be switched off completely. Log in with your own Spotify app (see the SpotifyControl page); without Premium only local mode works |
| Color filter | Brightness, contrast, saturation and hue of the whole picture, with presets (black and white, vivid, pale, high contrast, dark, bright). You choose whether it works in the game, in menus or both. Minecraft 26.1 to 26.4 |
| Durability | Tooltip line of tools, weapons and armor: `Durability: 209 / 250` (the left number green, gold or red), as a bar `[███▒▒▒▒▒▒▒]` or as a word. Settings: style, colors, label, show at full durability, only with Shift |
| Server resource packs | Unchanged copies of game files in a server pack are ignored; what the server changed is shown without dark mode, theme color, ore outlines or better grass on top; server buttons replace the DeuClient buttons, and a server-designed game menu is shown without the DeuClient wordmark |
| Large server packs | Font loading of big server resource packs is much faster, so the server no longer drops the connection while loading |
| Server list | Start button and arrows for sorting in the DeuClient style |
| Ore outlines | Every ore gets a one pixel border with a gradient in the color of its ore (dark corners, bright middle of the edges), copper in orange and turquoise. The look follows the pack New Glowing Ores by GridExpert (CC BY-NC-SA 4.0), drawn by code from the game's own textures. The pack's glow and connected borders are not part of it |

Both are on by default and built from the textures of the game or your resource pack when they load; switching reloads the textures. They do not glow in the dark.

## More comfort

| Feature | Description |
| --- | --- |
| Shulker preview | The content of a shulker box as a grid instead of the text list; the ender chest shows what it held when you last opened it |
| Chat heads | The sender's head in front of chat messages |
| 3D skins | The second skin layer (hat, jacket, sleeves, trousers) gets depth, for players nearby |

Always on, without a switch: where a HUD element or the minimap lies behind the chat, the chat background gets much more transparent, the chat keeps 16384 messages instead of 100, server addresses are pinged without a slow name lookup, and leaving a singleplayer world returns to the menu at once while the world is saved in the background. Each of these stays off if the matching original mod is installed.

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
