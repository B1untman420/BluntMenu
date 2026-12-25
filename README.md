<p align="center"><img src="docs/banner.png" alt="BluntMenu" width="640"></p>

<h1 align="center">BluntMenu</h1>

<p align="center">A GTA 6 story-mode mod menu with heroes, jobs, heists, car tools and Lua scripts.<br><b>Offline only.</b></p>

<p align="center">
  <a href="https://github.com/B1untman420/BluntMenu/releases/latest"><b>Download</b></a> ·
  <a href="https://discord.gg/u4nuxAuG77"><b>Discord</b></a> ·
  <a href="docs/LUA.md"><b>Make your own Lua menu</b></a>
</p>

## What you need

- Your own copy of the game, Xbox Series version **1.0.2.1**. Other versions aren't supported.
- A PC port that can load ViceHook mods, such as BluntPort.

The menu doesn't come with the game or a port.

## Install

1. Download `BluntMenu-v….zip` from [Releases](https://github.com/B1untman420/BluntMenu/releases/latest). Don't use the green **Code** button: the menu isn't in there.
2. Close the game.
3. Open the folder your port's `.exe` is in.
4. Copy `mods` and `xinput1_4.dll` from the zip into that folder. Say yes to replacing files.
5. Take any other menus (`.asi` files) out of `mods`.
6. Start the game, load into story mode, wait about 15 seconds and press **F4**.

| In the menu | Keyboard | Controller |
|---|---|---|
| Open or close | F4 | RB + D-pad left |
| Move, change a value | Arrow keys | D-pad |
| Pick | Enter | A |
| Go back | Backspace | B |
| Explain this option | H | |

## What's in it

- **You:** god mode, movement, outfits, looks, animations, wanted level, cash
- **Super heroes and villains:** Superman, Spider-Man, Ghost Rider, Thor, Iron Man, Venom, Thanos and more
- **Cars:** repair, paint, tuning, stance, drift, drive on walls and water, your own garage
- **Weapons:** every weapon, loadouts, portal, gravity and black hole guns
- **Jobs and heists:** stores, banks, armored trucks, being a cop, taxi, trucking, bounties
- **Big modes:** prison break, zombie outbreak, wanted survival, businesses to run
- **Blunt Session:** smoke tricks, a strain collection and a weed empire
- **World:** 1,400+ teleports, weather, disasters, aliens, a kaiju
- **Creating:** map editor, director mode, photo mode, freecam
- **Your way:** themes, auto rules, startup options, trophies, daily challenges, one hand mode, color blind colors
- **Slow PC?** Low FPS Mode cuts down cars and people

## New in v1.9

- Welcome Setup and the **Make It Yours** page: menu size, your name, sounds, PIN, Simple Mode and sharing your setup
- **Fix My Menu**: puts everything back to normal and saves a report
- On Startup, Auto Rules, Option Timer and Mission Safe Mode
- Stats, 27 trophies, daily challenges, a money goal and a session recap
- Photo Mode, Where I Died, Key Cheat Sheet and Spin The Wheel

A lot of this is new and hasn't been fully tested in the game. Save first, and tell us what doesn't work.

## Something not working?

- **Nothing opens:** `xinput1_4.dll` has to be beside your port's `.exe`.
- **"Plugins reloaded: 0 unloaded, 0 loaded":** use the `ViceHook.dll` from the zip, with `BluntMenu.asi` right beside it in `mods`.
- **An option is stuck on:** go to **Settings > Fix My Menu > Fix It**.
- **Still stuck:** ask on [Discord](https://discord.gg/u4nuxAuG77) and send `mods\ViceHook.log`.

Some antivirus programs flag mod menus. [SECURITY-AUDIT.txt](SECURITY-AUDIT.txt) lists what this one does on your PC.

## Credits

BluntMenu is a modified version of [Kerosene](https://github.com/ACDevkit/Kerosene) by ACDevkit and its contributors (MIT). It runs on [ViceHook](https://github.com/0x000NULL/vicehook) and uses parts of [VISE](https://github.com/letilav0/VISE). Licenses: [LICENSE](LICENSE), [ViceHook's license](docs/ViceHook-LICENSE.txt) and [all notices](docs/THIRD-PARTY.txt).

Not made by, connected to or approved by Rockstar Games or Take-Two Interactive. Don't use it online.
