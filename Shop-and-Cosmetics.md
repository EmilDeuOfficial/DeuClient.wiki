# Shop and cosmetics

All items in the shop are free. They are grouped in collections.

## Mythos collection (Mythos-Kollektion)

| Capes | Wings |
| --- | --- |
| Gold, Sternennacht, Flamme, Eiskristall, Smaragd, Dämon | Engel, Dämon, Eis, Phönix, Schatten, Smaragd |

The wings are animated 3D models made in Blockbench.

## Own capes

- Pixel editor for the 10x16 front of a cape
- Upload a cape PNG (64x32 or 128x64)
- Convert any image into a cape

Own capes are stored in `%APPDATA%\.deuclient\capes`.

## Equipping

Equipping in the launcher writes the choice into every modpack with DeuCore. You can also change it in game (mod menu, tabs **Capes** and **Flügel** / **Wings**); the launcher picks that choice up.

In game you can also:

- Let the wings replace the elytra, with their own flight animations
- Change the wing size
- Turn wing animation or cosmetics off

## Who can see them

The same service collects bug reports from the launcher and the game. The owner reads them at `<service address>/admin` with the admin token (own server: file `data/admin` in the data folder or the environment variable `ADMIN_TOKEN`; Cloudflare: `deploy-cosmetics.ps1` sets it and shows it once). After an update of the service files, copy them to the server again and run the install script once more.

Since v1.2.1 other DeuClient players see your name icon, wings (with their size, also in place of the elytra) and cape on every server. This works through an online service (`server/cosmetics` in the repository):

- While you are in a world, DeuCore sends your player ID, your selection and your own cape (at most 16 KB, larger ones are scaled down) and asks about the player IDs in the player list.
- Your Minecraft access token goes to Mojang only; the service asks Mojang to confirm the sign-in.
- Others see an entry only while it is fresh (8 minutes). It is deleted after 30 days without use.
- Since v1.3.1 changes show up within a few seconds for players who can see you. For players out of sight it can take up to a minute.
- Switch **Online sync** off in the mod menu to send nothing.

On offline mode servers others are not shown, because the player IDs differ. Players without DeuClient see none of this.
