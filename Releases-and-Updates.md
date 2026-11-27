# Releases and updates

## Publishing a version

1. Raise `version` in `package.json`. It needs three numbers (`1.0.0`); the release and the app show it as `v1.0`
2. Build both mods and the launcher (see [Building](Building)); this creates `release\DeuClient-Setup.exe` and `release\latest.yml`
3. Publish:

```powershell
npm run release
```

The script creates the GitHub release (for example `v1.0`) with the installer, its blockmap and `latest.yml`. It needs the GitHub CLI (`gh`) signed in with write access, and refuses if the release already exists or `latest.yml` does not match the version.

For a new mod version also raise `mod_version` in `mod/<project>/gradle.properties`.

## Automatic updates

Installed launchers check for a new release shortly after the start and every four hours. The update is downloaded in the background and installed when the launcher is closed, or right away with the restart button. Updates only work in the installed version.
