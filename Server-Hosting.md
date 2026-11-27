# Server hosting

The **Servers** page runs a Minecraft server on your own PC.

## Create

- Type: **Paper** or **Vanilla**, downloaded with checksum verification
- Minecraft version and port
- You must accept the [Minecraft EULA](https://aka.ms/MinecraftEULA)

## Run

- Start and stop
- Live console with command input
- Player list
- Local, LAN and public address
- Servers are stopped cleanly (the world is saved) when the launcher is closed

## Let friends join

The launcher can open the port in your router with **UPnP**. This only happens when you press the button. If your router does not support UPnP, forward the port by hand.

Opening a port makes your server reachable from the internet. Use a whitelist if only friends should join.

## Files

`%APPDATA%\.deuclient\servers\<id>` contains `server.json` (launcher settings), `server.jar`, `server.properties`, `eula.txt`, the world and, for Paper, `plugins`.
