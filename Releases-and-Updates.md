# Releases and updates

## Publishing a version

1. Raise `version` in `package.json`. It needs three numbers (`1.0.0`); the release and the app show it as `v1.0`
2. Build all mod targets and the launcher (see [Building](Building)); this creates `release\DeuClient-Setup.exe`
3. Publish:

```powershell
npm run release
```

The script creates the GitHub release (for example `v1.0`) with the installer as its only file. The release name is the version without anything in front. The script needs the GitHub CLI (`gh`) signed in with write access, and refuses if the release already exists or the installer in `release\` was built for another version.

For a new mod version also raise `mod_version` in `mod/<project>/gradle.properties`.

## Automatic updates

Installed launchers ask the GitHub API for the latest release shortly after the start and every four hours. Drafts and pre-releases are ignored. If the tag is a higher version, the launcher downloads `DeuClient-Setup.exe` in the background and compares it with the SHA-256 checksum GitHub reports for that file. A file that does not match is never run. The update is installed silently when the launcher is closed, or right away with the restart button. Updates only work in the installed version.

Keep the file name `DeuClient-Setup.exe` and tags like `v1.1` or `v1.1.2`, otherwise installed launchers do not find the update.

The code is in `electron/updater.ts`.
