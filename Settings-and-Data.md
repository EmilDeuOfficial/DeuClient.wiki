# Settings, files and data

## Launcher settings

| Setting | Default |
| --- | --- |
| Memory | A quarter of the system memory, between 2 and 8 GB (can be set per modpack) |
| Java | Automatic, or an own path |
| JVM arguments | `-XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200`, with profiles |
| Resolution | 1280 x 720, fullscreen optional |
| After start | Minimize the launcher (or keep it open, or close it) |
| Console | Shown on start |
| Parallel downloads | 12 |
| Language | German or English |
| Theme color | Green |
| Game priority | Normal |
| Start with Windows | Off |
| Animations | On |

Maintenance: open the logs folder, clear cache and logs.

## Data folder

`%APPDATA%\.deuclient`

| Path | Content |
| --- | --- |
| `instances\` | Modpacks, each with its own game folder |
| `shared\` | Versions, libraries, assets and natives shared by all modpacks |
| `runtime\` | Java downloaded by the launcher |
| `servers\` | Own servers |
| `capes\` | Own capes |
| `cache\`, `logs\` | Cache and logs |
| `settings.json` | Settings |
| `accounts-rust.json` | Accounts, tokens encrypted with Windows DPAPI (launchers before v1.5 used `accounts.json`, which is only read and never changed) |
| `discord.json` | Discord sign-in shared by all modpacks (contains login tokens) |

## Files in a modpack

| File | Meaning |
| --- | --- |
| `instance.json` | Modpack definition |
| `deu-managed.json` | Mods copied in by the launcher |
| `managed-removed.json` | Bundled mods you deleted |
| `deu-preinstalled.json` | Preinstalled mods already handled |
| `deu-content.json` | Content installed from Modrinth |
| `config\deucore.json` | DeuCore settings |
| `config\glasshud.json` | HUD |
| `config\discordglass.json` | Discord (contains login tokens) |
| `config\glassscout.json` | Scout |

## Migration from older names

A `%APPDATA%\.divinelauncher` folder from the earlier launcher is renamed to `.deuclient`, and data stored under the old "Divine" names is migrated on start. Newer files are never overwritten.
