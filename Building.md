# Building

## Tools

| Tool | Version | Purpose |
| --- | --- | --- |
| Windows | 10 or 11, x64 | Target system |
| Git | any | Source |
| Node.js | 20 or newer (tested with 24) | Launcher |
| JDK | 25 or newer (tested with 26) | DeuCore |
| Rust | stable, MSVC target | Launcher backend (`src-tauri`) |
| Visual Studio Build Tools | C++ workload | Linker for Rust; WebView2 ships with Windows 10 and 11 |

Gradle is downloaded by the wrapper in each mod folder. `JAVA_HOME` must point to the JDK:

```powershell
$env:JAVA_HOME = 'C:\Program Files\Java\jdk-26'
```

## Full build

```powershell
git clone https://github.com/EmilDeuOfficial/DeuClient.git
```

```powershell
cd DeuClient
```

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\build.ps1
```

This builds every `mod\mc*` project, runs `npm install` if needed and `npm run build`. Result: `release\DeuClient-Setup.exe`.

The first build downloads Minecraft and Fabric and compiles all Rust dependencies, so it takes noticeably longer.

## Step by step

DeuCore, one jar per target. A target is a file in `mod\mc26\targets`; some jars cover several Minecraft versions:

| Target | Minecraft |
| --- | --- |
| `26.4` | 26.4 |
| `26.3` | 26.3 |
| `26.2` | 26.2 |
| `26.1` | 26.1 to 26.1.2 |
| `1.21.11` | 1.21.11 |
| `1.21.10` | 1.21.9, 1.21.10 |
| `1.21.8` | 1.21.6 to 1.21.8 |
| `1.21.5` | 1.21.5 |
| `1.21.4` | 1.21.4 |
| `1.21.3` | 1.21.2, 1.21.3 |
| `1.21.1` | 1.21, 1.21.1 |

```powershell
cd mod\mc26; .\gradlew.bat build "-Ptarget=26.2"; cd ..\..
```

Without `-Ptarget` the 26.3 jar is built. Jars land in `mod\mc26\build\<target>\libs`.

Launcher:

```powershell
npm install
```

```powershell
npm run build
```

`npm run build` runs, in this order:

1. `npm run icons`: renders icons, installer images, fonts and cosmetic textures
2. `npm run embed-mod`: copies the built jars into `resources\mods` and writes `manifest.json` (needs **all** targets built)
3. `tauri build`: builds the interface to `dist` (`npm run build:renderer`), compiles the Rust backend and creates the NSIS installer in `src-tauri\target\release\bundle\nsis`
4. `node tools/collect-installer.cjs`: copies the installer to `release\DeuClient-Setup.exe`

`build\`, `dist\`, `src-tauri\target\` and `release\` are generated.

## Changed files after a build

A build rewrites some tracked files: font definitions in `mod\mc26`, the cape view files in `tools\capes`, the jars in `resources\mods`, `package-lock.json` and line endings. If you did not work on assets, these changes carry no new content. Only commit the files you meant to change, and check `git diff` before discarding anything.

## Own Azure client ID

Without an own client ID the launcher uses the public Microsoft Live client, like many open source launchers. To use your own:

1. [Azure portal](https://portal.azure.com): Microsoft Entra ID, App registrations, New registration
2. Account type "Personal Microsoft accounts only"
3. Redirect URI, platform "Public client/native": `https://login.microsoftonline.com/common/oauth2/nativeclient`
4. Under Authentication turn on "Allow public client flows"
5. Start the launcher with the environment variable `DEUCLIENT_AZURE_CLIENT_ID` set to your client ID (see `oauth_config` in `src-tauri/src/msauth.rs`)
6. New apps must be approved by Mojang for the Minecraft API: [request access](https://aka.ms/mce-reviewappid)
