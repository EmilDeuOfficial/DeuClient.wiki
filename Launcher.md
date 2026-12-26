# Launcher

The launcher has a frameless window with its own title bar, a narrow side bar and the account menu at the top right. Behind it all is a cabin built in Minecraft: sharp on the home page, soft at the edges, and it follows the mouse.

| Page | What it does |
| --- | --- |
| Home | Your player in 3D in front of the cabin, modpack picker and play button at the bottom left; on the right your latest modpacks, your servers and the developer's links |
| Modpacks | Create, import, edit and delete modpacks. See [Modpacks and mods](Modpacks-and-Mods) |
| Servers | Run your own server on this PC. See [Server hosting](Server-Hosting) |
| Shop | Capes and wings. See [Shop and cosmetics](Shop-and-Cosmetics) |
| Recommended | Hand-picked fair mods with one-click install |
| Settings | Game, Java, accounts, language, theme and maintenance |

## Accounts

Sign-in goes Microsoft, then Xbox Live, XSTS and Minecraft services. Several accounts can be saved and switched. Tokens are encrypted with Windows DPAPI and are never passed to the interface.

## Starting the game

While Minecraft runs, the **Play** button on the home page and in the modpack header turns into a red **Stop** button. It asks first, because stopping ends the game without saving the world.

The launcher uses its own start implementation:

1. Check and refresh the account token
2. Resolve the version data (and merge the Fabric profile)
3. Find a matching Java or download Temurin
4. Download the client jar and libraries in parallel with checksum verification
5. Download assets
6. Unpack native libraries
7. Prepare the modpack: default settings, DeuCore, preinstalled mods
8. Build the Java arguments and start the game

A console window shows the game log (can be turned off). It closes when Minecraft exits normally and stays open after a crash.

## Recommended mods

| Group | Mods (from Modrinth) |
| --- | --- |
| More FPS | Sodium, Lithium, FerriteCore, ImmediatelyFast, EntityCulling, More Culling, BadOptimizations, ModernFix, Packet Fixer, C2ME |
| Better visuals | Iris, Continuity, Not Enough Animations, Model Gap Fix |
| Comfort | Mod Menu, Jade, REI, Controlling, Reese's Sodium Options, Simple Voice Chat |

A mod is only offered if there is a build for the Minecraft version of the target modpack.

Zoom, minimap, world map, food values, shulker preview, chat heads, 3D skins, mouse tweaks and full brightness are built into [DeuCore](DeuCore-Mod), so they are not listed here.

## Theme color

Settings offers preset colors and a custom color. It recolors the launcher and, from the next game start, DeuCore (as long as "Wie Launcher" / "Same as launcher" is selected in game).

## Screenshots

The **Screenshots** tab of a modpack shows its pictures. Click one to open it; the bin below it moves it to the Windows recycle bin.
