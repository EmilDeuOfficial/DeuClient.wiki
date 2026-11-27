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

Overview, mods, resource packs, shaders, worlds, screenshots and settings (name, icon, memory, version).

## Content from Modrinth

Search with filters, view details, install including required dependencies, enable, disable, delete, check for updates and update all. Shaders need Iris.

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
