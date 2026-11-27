# Development

## Working together

The source is proprietary: work on it with the owner's permission (see the LICENSE).

Get the latest state before you start:

```powershell
git pull
```

Work on a branch:

```powershell
git switch -c my-change
```

Commit, push the branch and open a pull request:

```powershell
git push -u origin my-change
```

### Ignore rules

The repository contains no `.gitignore`. Before your first commit, add these lines to the file `.git\info\exclude` in your clone, so build outputs and local data are not committed:

```text
node_modules/
dist/
dist-electron/
release/
build/
target/
.gradle/
run/
*.exe
*.log
.claude/
```

## Launcher

| Command | Use |
| --- | --- |
| `npm run dev` | Vite dev server (port 5173) with hot reload for the interface; restart it after changes in `electron/` |
| `npm run start` | Build the launcher and start it |
| `npm run typecheck` | Type check |

The launcher started from the source folder uses the jars in `resources\mods`. After a mod change run `npm run embed-mod`.

## Mod

Run a development client:

```powershell
cd mod\mc26; .\gradlew.bat runClient "-Ptarget=26.3"
```

Typical loop for a mod change:

1. Edit the code
2. `.\gradlew.bat build` in the mod folder
3. `npm run embed-mod` in the repository root (needs all targets and the 1.21.4 mod built)
4. `npm run start`, or build a new installer

**Note:** every launcher copies its own bundled DeuCore into the modpack before each start. A jar copied into a modpack by hand is replaced.

When you add a German text to the mod, add the English text in `eu/deusmp/deucore/Tr.java`. Launcher texts live in `src/i18n.ts`.

## Testing a version

Each target has its own folder under `run\`. To check the finished jar the way a player runs it (not the development client):

```powershell
cd mod\mc26; .\gradlew.bat prodClient "-Ptarget=1.21.11"
```

With `-PprodJar=<path>` and `-Poverride_minecraft_version` / `-Poverride_fabric_api_version` the same jar can be checked on another patch version, for example the 26.1 jar on 26.1.1. Use `-Ddeucore.demo.audit=true` (see below) so that every mixin is applied once and a mismatch shows up in the log.

A change in the shared source must work for all targets: build them all before committing.

## Test modes

For development only.

### Launcher environment variables

| Variable | Effect |
| --- | --- |
| `DEUCLIENT_DATA_DIR` | Use another data folder (keeps your real data safe) |
| `DEUCLIENT_BUNDLED_MODS` | Use another folder with bundled mods |
| `DEUCLIENT_DRY_RUN=1` | Prepare a game start without starting Java |
| `DEUCLIENT_SCREENSHOT=<file.png>` | Save a screenshot of the interface and exit |
| `DEUCLIENT_SCREENSHOT_DELAY`, `DEUCLIENT_SCREENSHOT_WAIT` | Waiting times in milliseconds |
| `DEUCLIENT_SCREENSHOT_JS`, `DEUCLIENT_SCREENSHOT_PROBE` | JavaScript to run before the screenshot, or to print a value |
| `DEUCLIENT_WINDOW=<width>x<height>` | Window size for layout tests |
| `DEUCLIENT_TEST_JVM`, `DEUCLIENT_TEST_GAME` | Extra arguments for the game |
| `DEUCLIENT_AZURE_CLIENT_ID` | Own Azure client ID |

### Mod demo mode

JVM properties that open screens one after another and save screenshots to `run\screenshots`:

| Property | Effect |
| --- | --- |
| `-Ddeucore.demo=true` | DeuCore demo |
| `-Ddeucore.demo.exit=true` | Close the game afterwards |
| `-Ddeucore.demo.audit=true` | Apply all mixins at start and log the result (`[Audit]`) |
| `-Ddeucore.demo.world=<save>` | Load this save from `run\saves` |
| `-Ddeucore.demo.wings=<id>`, `-Ddeucore.demo.yaw=<degrees>` | Wings and view angle |
| `-Ddiscordglass.demo=true` | Discord window with test data |
| `-Dglasshud.demo=true` | HUD demo |
| `-Dglassscout.demo=true` | Scout demo |

```powershell
$env:JAVA_TOOL_OPTIONS = '-Ddeucore.demo=true -Ddeucore.demo.exit=true'
```

The Discord demo changes `run\config\discordglass.json`; back it up first if it contains your login.

## Known issues

- The uninstaller window is only partly dark
- Comments are mostly German; the modules still use the older `de.erik` packages and "Glass" names
