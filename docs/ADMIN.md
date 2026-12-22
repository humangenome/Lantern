# Lantern server admin guide

Ports, console commands, backups and settings of a Lantern server. On a rented server your host's panel sets the ports and
settings for you. Hosting your own is [not supported yet](https://github.com/HumanGenome/LanternServer#host-your-own).

## Ports

Players only enter the gameplay port. The app works out the others from these offsets, so keep them when you change it.

| Offset | Default | Purpose | Proto |
|--------|---------|---------|-------|
| +0 | 7777 | Gameplay (the join port) | UDP |
| +1 | 7778 | Reserved, unused | none |
| +2 | 7779 | Server query (Source A2S), for server lists and Discord bots | UDP |
| +3 | 7780 | RCON, for the app's **Console** tab | TCP |
| +4 | 7781 | HTTP API: the app checks the server here before it joins, and the **World** window uses it | TCP |

Open and forward +0, +2 and +4. With +4 closed, the server can still show as online, but
**Connect** waits and then says the server hasn't loaded its world. Don't forward +3: RCON sends your password
unencrypted. To use the Console tab from outside your network, use a VPN, or let in only the IP address you connect
from, on your router and in the server's firewall. The reserved port (+1) is not listened on and needs no firewall rule.

## Console commands

Type these in the app's **Console** tab, or in any Source RCON tool. Both need the server's admin (RCON) password.

| Command | What it does |
|---------|--------------|
| `help` | Lists the commands |
| `status` | Shows if the game is running and how many players are on |
| `players` | Lists who is on and for how long |
| `ping` | Answers `pong` |
| `save snapshot` | Backs up the world as the game last saved it |
| `save list` | Lists the 20 newest backups |

After 5 wrong passwords in 10 minutes the server turns your address away for 1 minute, then longer each time, up to
15 minutes. The right password doesn't work until that time is over.

## Backups

The app's **World** window lists the backups, downloads or restores one, and uploads a world. Restoring is not a console
command.

An uploaded world is a zip with the save folder at its top level and a non-empty `World.csav` inside it, for example
`<save folder>/World.csav`. Any other zip is refused, and the world is not changed.

The same actions are on the HTTP API:

| Request | What it does |
|---------|--------------|
| `GET /api/v1/snapshots` | Lists the backups |
| `GET /api/v1/snapshots/<id>/download` | Downloads one as a zip |
| `POST /api/v1/snapshots/<id>/restore` | Restores one |
| `POST /api/v1/snapshots/import-restore` | Uploads a world and restores it |

These requests are signed with a key made from the RCON password. The headers and the signature are described at the top of
[LanternHttpService.cs](https://github.com/HumanGenome/LanternServer/blob/main/src/server/LanternServer/Services/LanternHttpService.cs).

## Settings

`LanternServer\appsettings.json`, under `Lantern`:

| Setting | Default | What it does |
|---------|---------|--------------|
| `InstanceId` | `lantern-local` | This server's own ID. Keep it the same. |
| `ServerName` | `Lantern Grounded 2 Server` | The name in server lists |
| `GameplayPort`, `QueryPort`, `RconPort`, `HttpPort` | 7777, 7779, 7780, 7781 | The ports above. Change all four together. |
| `RconPassword` | empty | The admin password. While it is empty, the console and the **World** window are off. |
| `LanternAuthPassword` | empty | The password the app asks players for. The host gives the game the same one. |
| `SnapshotsEnabled` | `true` | Also backs up the world when the game saves, at most once every 45 seconds. These backups are deleted after 30 days. |
| `Mods` | empty | The mods the app lists for this server. See [MODS.md](MODS.md#list-your-mods-in-the-app). |

`ServerPassword` is an old setting that does nothing.

## What is in the server download

```text
LanternServer\
  LanternServer.exe      console, server query, HTTP API and backups
  appsettings.json       the settings above
ue4ss\                   the mod loader and the mod that starts the world
engine-ini\              example Engine.ini files for the server and the player
redist\                  software renderer for a PC with no graphics card, and the UE4SS loader
warp\                    notes on the software renderer
host-instance.ps1        starts the game on a fixed set of processor cores, nothing else
steam_appid.txt          Grounded 2's Steam ID
```
