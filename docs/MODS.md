# Mods on Lantern

Lantern loads [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) mods on the server and in the players' games.

## Add a mod to your game

1. Press **Connect** once, so Lantern adds its files to the game.
2. In your Steam library, open `steamapps\common\Grounded2\Augusta\Binaries\Win64\ue4ss\Mods`.
3. Put the mod's folder there, so you have `<ModName>\Scripts\main.lua`.
4. Add an empty file named `enabled.txt` to the mod's folder.

Use `enabled.txt`, not `mods.txt`. Lantern can replace `mods.txt` when the app updates.

Your mods only load when you press **Connect** in Lantern. Grounded 2 started from Steam runs without them.

## Add a mod to the server

The server loads mods from `ue4ss\Mods` in the server download, in the same layout. If you add a line to `mods.txt` there, keep Windows line endings
(CRLF): UE4SS can misread a file that mixes both kinds. On a rented server, ask your host to add the mod.

## List your mods in the app

The app's **Mods** tab shows players which mods a server needs. It only shows the list. Players install the mods themselves.
The list comes from `LanternServer\appsettings.json`, and a change shows up without a restart:

```json
{
  "Lantern": {
    "Mods": {
      "Required": [
        { "Id": "bigger-backpack", "Name": "Bigger Backpack", "Version": "1.2.0", "Notes": "Get it from the mod's Nexus page." }
      ],
      "Recommended": [],
      "Blocked": [
        { "Id": "free-camera", "Reason": "Not allowed on this server" }
      ]
    }
  }
}
```

## Write your own

- A Lua mod is a folder with `Scripts\main.lua` and an `enabled.txt`.
- Read and change game objects on the game thread (`ExecuteInGameThread`), and never block the UE4SS async loop.
- Native (C++) plugins: load the DLL from a small Lua mod with `package.loadlib(path, "*")`, which runs its `DllMain`.
  Don't build it as a UE4SS C++ mod. Those crash Grounded 2 on a `CppUserModBase` layout mismatch.
- Don't change Grounded 2's own files. Keep everything in the `ue4ss` folder, so Steam updates keep working.

## Lantern's own mods

Leave these in place. Joining doesn't work without them.

- `g2_sshost` (server): drives the host through the lobby into the saved or new
  world and keeps the connected players with it.
- `LanternConnect` (client): waits for the game's own sign-in and main menu,
  then joins the server at the address the app gives it.

Don't post anti-cheat bypasses or pirated game files in issues or pull requests.
