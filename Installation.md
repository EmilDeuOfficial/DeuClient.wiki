# Installation

## Requirements

- Windows 10 or 11, 64 bit
- A Microsoft account that owns Minecraft Java Edition
- An internet connection for the first start of each Minecraft version

Java does not need to be installed: the launcher finds a suitable Java or downloads Eclipse Temurin.

## Install

1. Download `DeuClient-Setup.exe` from the [latest release](https://github.com/EmilDeuOfficial/DeuClient/releases/latest), or [build it yourself](Building).
2. Run it. You can choose the install folder; the installer creates a desktop and a Start menu shortcut and can start DeuClient right away.
3. The installer is not code signed, so Windows SmartScreen may show a warning.
4. The installer is in English. When you install over an old launcher (before v1.5, built with Electron), it tries to remove that old installation first. Your modpacks and settings are kept.

## First start

On the very first start a short setup asks what matters most to you (maximum FPS, balanced or best visuals). From that and your PC it sets memory, Java arguments, process priority and the DeuCore features. You can skip it or run it again in the settings.

1. Press **Mit Microsoft anmelden** / **Sign in with Microsoft** and sign in in the window that opens. There is no offline login. After the update to v1.5 everybody has to sign in once again.
2. The default modpack **DeuClient** (Fabric, Minecraft 26.4) is already there. Press **Spielen** / **Play**. For another version with DeuCore, create a Fabric modpack with any Minecraft version from 1.21 to 26.3.
3. On the first start the launcher downloads Minecraft, libraries, assets, Fabric, Fabric API, the performance mods and, if needed, Java.
4. In game, press **Right Shift** to open the DeuClient mod menu.

## Uninstall

Use "Apps" in the Windows settings. Your data in `%APPDATA%\.deuclient` (modpacks, worlds, accounts) is kept. Delete that folder by hand if you want to remove everything.
