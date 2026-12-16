# Troubleshooting

## Report a bug

The launcher has a **Report a bug** button in the sidebar, and the DeuCore menu (Right Shift) has a **Report a bug** tab. The launcher sends title, description, launcher version, the Minecraft version of the selected modpack, the Windows version and your player name (optionally the last lines of the game output). The menu tab opens the report form in your browser with the mod and Minecraft version filled in. If the report service cannot be reached, the launcher offers to open a GitHub issue instead. Each sender can send five reports per hour.

## A change to the mod does not show up in game

The installed launcher copies its **own bundled** `DeuCore.jar` into the modpack before every start. Copying a jar into the modpack by hand is undone. Build and run a new installer, or start the launcher from the source folder with `npm run start`. See [Development](Development).

## The launcher asks me to sign in again after the update

Since v1.5 the launcher runs on Tauri with a Rust backend and stores accounts in a new encrypted file (`accounts-rust.json`). Tokens saved by older versions cannot be read, so sign in with Microsoft once. Modpacks, worlds and settings are kept.

## Windows warns about the installer

The installer is not code signed. Only run installers from this repository's releases or ones you built yourself.

## Login says the app is not approved

This happens with an own Azure application that Mojang has not approved yet. See [Building](Building#own-azure-client-id), or leave the client ID empty.

## The game does not start

- Keep the console window on and read the last lines
- Open the logs folder in the settings
- Set Java back to automatic
- Disable recently added mods
- Create a new modpack to rule out a broken config

## Shaders do nothing

Install Iris in the same modpack.

## Discord does not connect

- The Discord desktop app must be running
- Press **Sign in** in the Discord window (Ctrl + Y) and accept the dialog in Discord
- Use **Reset login** in the Discord settings tab
- With an own app: check ID, secret and the redirect `http://localhost`

## Friends cannot join my server

Check that the server is running, give friends outside your network the public IP and open the port (UPnP button or manual forwarding). Some internet providers do not give you a public IPv4 address; port forwarding does not work there.

## Cosmetics are not visible to others

- Both players need DeuClient v1.2.1 or newer with **Online sync** switched on (in v1.2 the sign-in did not work)
- Wait a few seconds after joining or changing your selection (up to a minute for the icon of players out of sight)
- Offline mode servers are not supported
- The game log (`logs/latest.log` in the modpack folder) says what happens: look for lines starting with `Online-Cosmetics:`
- Running the service yourself: it has to be as new as the mod. Copy `server/cosmetics` to the server again and restart it

See [Shop and cosmetics](Shop-and-Cosmetics#who-can-see-them).
