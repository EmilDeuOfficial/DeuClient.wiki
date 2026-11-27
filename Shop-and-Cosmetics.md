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

Cosmetics are drawn by your own client. Other DeuClient players only see them if the server forwards them over the `deucore:` plugin channels (see [Mod architecture](Mod-Architecture#network)). A server plugin for this is **not part of this repository**, so on normal servers only you see your cosmetics. The same applies to the DeuClient icon next to other players' names.
