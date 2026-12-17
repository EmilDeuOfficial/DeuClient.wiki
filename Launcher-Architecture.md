# Launcher architecture

Tauri 2: a React interface and a Rust backend that only talk through one command.

```text
src/ (React)  --window.deu-->  src/bridge.ts  --invoke("ipc")-->  src-tauri/src/ipc.rs  -->  modules
```

## Backend (`src-tauri/src/`)

| File | Responsibility |
| --- | --- |
| `lib.rs` | App start, windows, panic log, events on exit |
| `ipc.rs` | The one Tauri command `ipc(channel, args)`; one match arm per channel |
| `msauth.rs`, `accounts.rs`, `crypt.rs` | Microsoft, Xbox, XSTS and Minecraft login, encrypted account storage (DPAPI) |
| `versions.rs` | Mojang version data and Fabric profiles |
| `java.rs` | Find Java or download Temurin |
| `launch.rs` | Start implementation |
| `instances.rs`, `datapacks.rs`, `worlds.rs`, `nbt.rs` | Modpacks, default profile, screenshots, statistics, world settings |
| `deucore.rs`, `setup.rs` | Copy and update bundled mods, first start setup |
| `modrinth.rs` | Modrinth API v2, installs, updates, `.mrpack`, preinstalled mods |
| `servers.rs`, `upnp.rs` | Own servers and port forwarding |
| `capes.rs` | Cape and wing selection, own capes |
| `settings.rs` | Settings and defaults |
| `updater.rs` | Automatic updates |
| `console.rs`, `misc.rs` | Console window, file dialogs, images |
| `net.rs`, `store.rs`, `paths.rs`, `errors.rs`, `events.rs`, `migrate.rs`, `util.rs` | Downloads, atomic JSON storage, paths, error messages, events to the interface, migration |

Also in `src-tauri/`: `tauri.conf.json` (window, bundle, installer), `capabilities/default.json` (what the windows may do) and `nsis/` (installer template and theme).

## IPC

The interface calls `window.deu.invoke(channel, ...args)`; `src/bridge.ts` turns it into the Tauri command `ipc`, and `ipc.rs` matches the channel name. Results come back as data or as an error message that the interface shows. Rust sends events (progress, game state) with `emit`; the interface listens with `window.deu.on(channel, callback)`.

Channel groups: `window`, `app`, `shell`, `deucore`, `update`, `settings`, `accounts`, `instances`, `versions`, `game`, `servers`, `capes`, `java`, `dialog`, `modrinth`, `console`.

To add a feature:

1. Put types in `shared/types.ts`
2. Implement it in a module under `src-tauri/src/`
3. Add a match arm for the channel in `ipc.rs`
4. Add a typed call in `src/api.ts`
5. Use it in a page

## Interface (`src/`)

| File | Responsibility |
| --- | --- |
| `App.tsx` | Layout and pages |
| `store.tsx` | State |
| `bridge.ts`, `api.ts` | `window.deu` on top of Tauri and the typed calls |
| `i18n.ts`, `locales/`, `autotranslate.ts` | Interface texts: German and English in `i18n.ts`, one file per further language in `locales/` (Spanish, French, Italian, Portuguese, Russian, Chinese, Japanese, Hindi); `autotranslate.ts` translates texts built into pages, other languages show them in English |
| `theme.ts` | Rotates all green tones to the theme color |
| `tint.ts`, `components/Emblem.tsx` | Recolor the DeuClient logo in the theme color |
| `press.ts` | Quiet press animation for every button |
| `pages/` | Home, Modpacks, Instances, WorldEditor, Servers, Shop, Extras, Settings |
| `components/` | Title bar, sidebar, splash, shared controls, 3D player and wing renderer |

Colors are defined in `tailwind.config.js` and `src/index.css`.

## Security

- The interface has no system access of its own: everything goes through the `ipc` command, and `capabilities/default.json` limits what the windows may do
- The production build gets a strict Content Security Policy (see `vite.config.mts`)
- Account tokens stay in the Rust backend and are encrypted with DPAPI
