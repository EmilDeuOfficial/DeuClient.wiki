# Discord

The Discord module talks to the **Discord desktop app** on the same PC through its local interface. The desktop app must be running; the web version does not work.

## Connecting

- Open the Discord window and press **Sign in**. Only then Discord asks you to authorize; nothing pops up on its own at game start.
- The sign-in is shared by all modpacks of the launcher. Discord sign-ins expire after about a week; the mod then shows a notice and you press **Sign in** again.
- By default the module uses the public application ID of Discord's StreamKit overlay.
- Alternatively turn on **Own Discord app** in the settings and enter your application ID and client secret from the [Discord developer portal](https://discord.com/developers/applications). Add `http://localhost` as redirect. Discord restricts the `rpc` scopes of unapproved applications to the owner and invited testers. Rich Presence is available with an own app.
- **Reset login** removes the stored login.

## Default keys

| Action | Key |
| --- | --- |
| Open Discord window | Ctrl + Y |
| Mute | Ctrl + Shift + M |
| Deafen (also mutes) | Ctrl + D |
| Show or hide call overlay | Ctrl + Shift + H |
| Leave call | not set |

The keys can be changed in the settings tab.

## Window

| Tab | Content |
| --- | --- |
| Call | Friends and servers on the left, voice channels, the running call with mute, deafen and leave |
| Text | Friends and servers on the left, text channels and messages |
| Settings | Overlay, connection and keys |

## Call overlay

Shows the channel, members, who is speaking, mute states and ping. Position (four corners), only speaking members, notifications, size, background and transparency can be set.

## Friends list

Discord does not hand its friends list to local apps, so DeuClient keeps its own:

- Added automatically from direct message notifications and direct calls
- Added with the star next to a call member or a message author
- Removed with the cross (a person comes back on a new message or call)

The direct chat of a friend is only known after a message or call from them. Before that, DeuClient opens their profile in the Discord app. Online status is not available.

## Limits of Discord's interface

DeuClient can read messages, list text and voice channels, join calls and open a channel in the Discord app. It **cannot send messages** and cannot list your friends or direct messages. Writing happens in the Discord app.

Using your account token to get around this would be a self-bot, which breaks Discord's terms. Please do not add such a feature.

## Config file

`config/discordglass.json`. **Do not share this file**: after connecting it contains your Discord login tokens (and your client secret if you use an own app).
