# Releases and updates

## Publishing a version

1. Raise the version in `package.json`, `src-tauri/tauri.conf.json` and `src-tauri/Cargo.toml`. It needs three numbers (`1.5.0`); the release and the app show it as `v1.5`
2. Build all mod targets and the launcher (see [Building](Building)); this creates `release\DeuClient-Setup.exe`. `npm run build` rewrites some tracked files; check `git status` before committing
3. Publish:

```powershell
npm run release -- notes.md
```

The script creates the GitHub release (for example `v1.5`, with the text from `notes.md`) with the installer as its only file. The release name is the version without anything in front. The script needs the GitHub CLI (`gh`) signed in with write access, and refuses if the release already exists or the installer for this version is missing.

For a new mod version also raise `mod_version` in `mod/<project>/gradle.properties`.

## Automatic updates

Installed launchers ask the GitHub API for the latest release at every start and then every four hours. Drafts and pre-releases are ignored. If the tag is a higher version, the launcher downloads `DeuClient-Setup.exe` and compares it with the SHA-256 checksum GitHub reports for that file. A file that does not match is never run. Updates only work in the installed version.

At the start this happens in the loading screen: the update is downloaded with a progress bar, installed silently and the launcher starts again. The loading screen goes on without it when the check takes longer than 8 seconds, when the download makes no progress for 30 seconds, or when you press **Download in the background**. The same version is installed automatically only once an hour, so a failing installer cannot keep the launcher from opening.

Updates found later, or left to the background, are installed silently when the launcher is closed, or right away with the restart button.

Keep the file name `DeuClient-Setup.exe` and tags like `v1.1` or `v1.1.2`, otherwise installed launchers do not find the update.

The code is in `src-tauri/src/updater.rs`. Launchers before v1.5 (Electron) update through the same release file: the new installer tries to remove the old installation, and everybody signs in once again.
