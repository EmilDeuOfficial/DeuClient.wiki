# Launcher architecture

Electron with two halves that only talk over IPC.

```text
src/ (React)  --window.deu-->  electron/preload.ts  --IPC-->  electron/main.ts  -->  modules
```

## Main process (`electron/`)

| File | Responsibility |
| --- | --- |
| `main.ts` | Windows, IPC handlers, console window, screenshot test mode |
| `preload.ts` | The only bridge: `window.deu.invoke(channel, ...)` and `window.deu.on(channel, callback)` |
| `auth/` | Microsoft, Xbox, XSTS and Minecraft login, encrypted account storage |
| `game/versions.ts` | Mojang version data and Fabric profiles |
| `game/java.ts` | Find Java or download Temurin |
| `game/launch.ts` | Start implementation |
| `game/instances.ts` | Modpacks, default profile, screenshots, statistics |
| `game/deucore.ts` | Copy and update bundled mods |
| `game/worlds.ts` | Read and write world settings |
| `modrinth.ts` | Modrinth API v2, installs, updates, `.mrpack`, preinstalled mods |
| `servers.ts`, `upnp.ts` | Own servers and port forwarding |
| `capes.ts` | Cape and wing selection, own capes |
| `settings.ts` | Settings and defaults |
| `updater.ts` | Automatic updates |
| `util/` | Downloads, paths, atomic JSON storage, NBT, errors, migration |

## IPC

Handlers are registered in `main.ts`. `handle()` wraps each result as `{ ok, data }` or `{ ok, error }`; the preload unwraps it and throws on errors.

Channel groups: `window`, `app`, `shell`, `deucore`, `update`, `settings`, `accounts`, `instances`, `versions`, `game`, `servers`, `capes`, `java`, `dialog`, `modrinth`, `console`.

To add a feature:

1. Put types in `shared/types.ts`
2. Implement it in a module under `electron/`
3. Register a channel in `main.ts`
4. Add a typed call in `src/api.ts`
5. Use it in a page

## Interface (`src/`)

| File | Responsibility |
| --- | --- |
| `App.tsx` | Layout and pages |
| `store.tsx` | State |
| `api.ts` | Typed bridge |
| `i18n.ts`, `autotranslate.ts` | German and English texts |
| `theme.ts` | Rotates all green tones to the theme color |
| `pages/` | Home, Modpacks, Instances, WorldEditor, Servers, Shop, Extras, Settings |
| `components/` | Title bar, sidebar, splash, shared controls, 3D player and wing renderer |

Colors are defined in `tailwind.config.js` and `src/index.css`.

## Security

- The interface has no Node access
- The production build gets a strict Content Security Policy (see `vite.config.mts`)
- Account tokens stay in the main process
