# Modpacks, mods and worlds

Every modpack (called "instance" in the code) has its own game folder under `%APPDATA%\.deuclient\instances\<id>`.

## Creating a modpack

Choose a name, icon, Minecraft version (snapshots optional) and the loader:

- **Fabric**: mods and DeuCore
- **Vanilla**: plain Minecraft

Fabric modpacks can also be created **without DeuClient mods**, which gives plain Fabric with only your own mods.

`.mrpack` files from Modrinth can be imported.

The default modpack "DeuClient" cannot be deleted. Deleting any other modpack removes its folder **permanently**, including its worlds.

Changing the Minecraft version of a modpack moves the old `mods` folder to a `mods_backup_...` folder so nothing incompatible is loaded.

## Tabs of a modpack

Overview, mods, resource packs, shaders, datapacks, worlds, screenshots and settings (name, icon, memory, version).

## Content from Modrinth

Search with filters, view details, install including required dependencies, enable, disable, delete, check for updates and update all. Shaders need Iris; the hint about it disappears once Iris is installed and enabled.

## Adding your own files

Drag `.jar` and `.zip` files from the Explorer into an open modpack, or onto its card in the list. The launcher sorts them by their content:

| File | Goes to |
|---|---|
| `.jar` with `fabric.mod.json` | `mods` |
| `.zip` with `pack.mcmeta` and `assets/` | `resourcepacks` |
| `.zip` with `pack.mcmeta` and `data/` | `datapacks` |
| `.zip` with `shaders/` | `shaderpacks` |

Other files are refused with a message. An older version of the same mod is disabled, not deleted.

## Datapacks

Datapacks of a modpack live in its `datapacks` folder and are searched and installed like mods. With DeuCore the game loads that folder in every world, newly created ones too, and enables new packs by itself; you can still switch a pack off per world. Without DeuCore (vanilla or a version DeuCore does not support) the launcher copies them into the existing worlds before each start and removes its copies again when you remove the pack. A world you create during that session gets them at the next start.

## Preinstalled mods

Fabric modpacks with DeuClient mods get these from Modrinth:

- Sodium
- Lithium
- FerriteCore
- ImmediatelyFast
- EntityCulling

Each is installed once. If you delete one, it stays deleted (remembered in `deu-preinstalled.json`).

## DeuCore

DeuCore is copied from the launcher into every supported modpack before each start. A different copy is replaced. If you delete it, it is not copied again until you restore it in the modpack overview.

## New modpack defaults

New modpacks start with the files in [`resources/default-profile`](https://github.com/EmilDeuOfficial/DeuClient/tree/main/resources/default-profile) (`options.txt` and mod configs). Existing files are never overwritten. The accessibility welcome screen of Minecraft is turned off.

## Worlds

The worlds tab can edit:

- World name
- Game mode
- Difficulty
- Cheats
- Game rules

Both the layout since Minecraft 26.1 and the older `level.dat` layout are supported. Editing and deleting are blocked while Minecraft is running that modpack. Deleted worlds are moved to the Windows recycle bin.
