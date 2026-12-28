# Lua Menus

Make your own BluntMenu menus in Lua: buttons, switches, spawns, drawing on the screen. No compiler, no restart.
This is the manual for **Lua API 1** (BluntMenu v1.3).

- [Start here](#start-here)
- [The header](#the-header)
- [Menus and rows](#menus-and-rows)
- [Time, waiting and events](#time-waiting-and-events)
- [Messages, keys and saving](#messages-keys-and-saving)
- [You](#you)
- [Spawning and finding things](#spawning-and-finding-things)
- [Things: peds, vehicles, objects](#things-peds-vehicles-objects)
- [The world](#the-world)
- [Drawing](#drawing)
- [BluntMenu's own options](#bluntmenus-own-options)
- [Limits, and what a script can't do](#limits-and-what-a-script-cant-do)
- [When it doesn't work](#when-it-doesnt-work)

## Start here

1. Make a text file `My Menu.lua` in `mods\BluntMenu\lua`:

   ```lua
   -- name: My Menu
   -- author: You
   -- version: 1.0
   -- api: 1

   local menu = blunt.menu("My Menu", "What it's for.")

   menu:button("Say Hello", "Shows a message.", function()
     blunt.notify("Hello from Lua")
   end)
   ```

2. In the game open **Lua Menus** and press **Reload Scripts**.
3. Your menu is at the top of that page. Change the file, press Reload Scripts again, and the new version runs.

Thirteen examples come with BluntMenu, switched off. Start with *Hello Menu* (one of each kind of row); the others are small
finished menus: a checkpoint race, a drag timer, a dog pack, tag, fireworks and more.
Switch them on in **Lua Menus** with **Run ...**, and copy from them.

To share a menu, send the `.lua` file. To use someone else's, put it in the same folder.

## The header

Comments in the first lines of the file. All of them are optional.

| Line | What it does |
| --- | --- |
| `-- name: My Menu` | the name shown in Lua Menus (otherwise the file's name) |
| `-- author: You` | shown with the script |
| `-- version: 1.0` | shown with the script |
| `-- api: 1` | the API it was written for. An older BluntMenu then says so instead of failing halfway |
| `-- start: off` | off until somebody switches it on. Without it, a new script starts on its own |

`blunt.api` is the API number and `blunt.version` the menu's version.

## Menus and rows

`blunt.menu(title, description)` makes a menu on the Lua Menus page and returns it. Then add rows, with a colon:

| Call | The function you give gets |
| --- | --- |
| `menu:button(label, description, fn)` | nothing |
| `menu:toggle(label, description, on, fn)` | `true` or `false` |
| `menu:number(label, description, value, min, max, step, fn)` | the number |
| `menu:choice(label, description, list, index, fn)` | the index (from 1) and the text |
| `menu:text(label, value, description)` | (`value` is text, or a function that returns it, asked 4 times a second while you look at the page) |
| `menu:submenu(label, description)` | (returns a new menu to add rows to) |

Except for a button's, the functions are optional. More for menus:

- `menu:clear()` takes every row off, to build the menu anew.
- `menu:setTitle(title)` renames it.
- `menu:open()` opens it on the screen. It returns false while the menu is brand new: it can open from the next frame on.

Every row call except `submenu` returns the row:

- `row:get()` returns its value (a choice: the index and the text).
- `row:set(value)` changes it, **without** calling its function.
- `row:setLabel(label, description)` renames it.

```lua
local speed = menu:number("Speed", "In m/s.", 20, 5, 60, 5)
menu:button("Go", "Sends your car off.", function()
  local car = blunt.player.vehicle()
  if car then car:setSpeed(speed:get()) end
end)
```

## Time, waiting and events

| Call | What it does |
| --- | --- |
| `blunt.time()` | seconds, counting up |
| `blunt.after(seconds, fn)` | runs `fn` once, later. Returns an id |
| `blunt.every(seconds, fn)` | runs `fn` again and again. Returns an id |
| `blunt.cancel(id)` | stops an `after` or `every` |
| `blunt.start(fn)` | runs `fn` from the next frame on, and lets it wait |
| `blunt.wait(seconds)` | waits. **Only inside `blunt.start`**. Without a number: until the next frame |
| `blunt.onTick(fn)` | runs `fn(dt)` every frame; `dt` is the seconds since the last one |
| `blunt.onDraw(fn)` | runs `fn` when the screen is drawn ([Drawing](#drawing)) |
| `blunt.onStop(fn)` | runs `fn` when the script is switched off, reloaded, or Turn Everything Off is pressed (not after an error) |

```lua
blunt.start(function()
  for i = 3, 1, -1 do
    blunt.notify("Boom in " .. i)
    blunt.wait(1)
  end
  local x, y, z = blunt.player.offset(0, 25, 0)
  if x then blunt.world.explosion(x, y, z) end
end)
```

Frames aren't equally long on every PC, so use `dt` or `blunt.time()` for anything that moves. Prefer `every` to `onTick`
when a few times a second is enough.

## Messages, keys and saving

- `blunt.notify(text)` shows a message (5 a second at most).
- `blunt.log(...)` writes to BluntMenu's log file. `print` does the same.
- `blunt.key(name)` is true while a key is down, `blunt.keyPressed(name)` in the frame it goes down. Ask `keyPressed` from `onTick`.
- `blunt.menuOpen()` is true while BluntMenu is open: a good reason to ignore keys.
- `blunt.save(name, value)` keeps text, a number or true / false in a file of this script's own; `nil` removes it.
- `blunt.load(name, default)` returns it, or `default`.

**Keys:** `A` to `Z`, `0` to `9`, `F1` to `F12`, `SPACE`, `SHIFT`, `CTRL`, `ALT`, `TAB`, `ENTER`, `UP`, `DOWN`, `LEFT`, `RIGHT`,
`INSERT`, `DELETE`, `HOME`, `END`, `PAGEUP`, `PAGEDOWN`, `MOUSE1` (left), `MOUSE2` (right), `MOUSE3` (middle).

Names for `save` are letters, digits, `_`, `-` and `.`. A script can keep 200 values, text up to 4,000 characters.

## You

Positions are three numbers, `x, y, z`, in metres. Headings are degrees. Speeds are metres a second (times 3.6 for km/h).

| Call | What it does |
| --- | --- |
| `blunt.player.ped()` | you, as a [thing](#things-peds-vehicles-objects) |
| `blunt.player.position()` | `x, y, z` |
| `blunt.player.teleport(x, y, z)` | goes there. Without `z`: onto the ground |
| `blunt.player.heading()`, `blunt.player.setHeading(degrees)` | where you face |
| `blunt.player.look()` | the camera's direction, `x, y, z` of length 1 |
| `blunt.player.offset(right, forward, up)` | the place that far from you, `x, y, z` |
| `blunt.player.health()` | your health and the most it can be |
| `blunt.player.heal(amount)` | heals you; without a number, fully |
| `blunt.player.wanted()`, `blunt.player.setWanted(stars)` | 0 to 5 |
| `blunt.player.vehicle()` | what you're in, or nil |
| `blunt.player.enter(vehicle, seat)` | puts you in; seat 0 is the driver's |
| `blunt.player.giveWeapon(name)` | gives the first weapon whose name fits; returns true and its name |
| `blunt.player.runSpeed(times)` | 1 to 5; without a number, returns it |

## Spawning and finding things

```lua
blunt.spawn.ped("m_coa_dog_m_00", function(dog)
  if dog then dog:follow(blunt.player.ped()) end
end)
```

- `blunt.spawn.vehicle(model, x, y, z, heading, fn)`
- `blunt.spawn.ped(model, x, y, z, heading, fn)`
- `blunt.spawn.object(model, x, y, z, heading, fn)` (an object ignores the heading: use `setHeading` in `fn`)
- the short form of all three: `(model, fn)`, right in front of you
- `blunt.spawn.clear()` removes everything this script spawned

The game needs a moment to load a model, so the thing arrives in `fn`, not as a result. The call itself returns `true`, or
`false` and the reason. Model names are the ones in BluntMenu's own lists, `mods\BluntMenu\vehicles.txt`, `peds.txt` and
`objects.txt`. If the game couldn't make it after all, `fn` is never called.

- `blunt.nearby.peds(radius, most)` and `blunt.nearby.vehicles(radius, most)` return lists (radius up to 150 m, 48 things at most), without you.
- `blunt.aim(range)` returns what the middle of the screen points at: `x, y, z, thing`. `thing` is nil for walls and ground; everything is nil for the sky.

```lua
for _, ped in ipairs(blunt.nearby.peds(20)) do ped:handsUp(5) end
```

## Things: peds, vehicles, objects

A thing you keep can disappear: the game cleans up. Every call on a thing that's gone is harmless and returns `false` or nothing.

**Anything**

| Call | |
| --- | --- |
| `thing:exists()`, `thing:kind()` | is it still there; `"ped"`, `"vehicle"` or `"object"` |
| `thing:position()`, `thing:setPosition(x, y, z)` | |
| `thing:heading()`, `thing:setHeading(degrees)` | |
| `thing:velocity()`, `thing:setVelocity(x, y, z)` | 150 m/s at most; somebody on their feet is thrown that way |
| `thing:speed()` | |
| `thing:freeze(on)` | holds it where it is |
| `thing:setAlpha(0 to 255)` | see-through to solid |
| `thing:health()`, `thing:setHealth(number)`, `thing:dead()` | |
| `thing:delete()` | your script's own things, and ordinary people and cars of the street. Never you, the car you're in, or what BluntMenu or a mission made |

None of the calls that change a thing work on you: use `blunt.player`.

**Peds** (not you)

| Call | |
| --- | --- |
| `ped:follow(thing, distance)` | |
| `ped:goTo(x, y, z, speed)` | speed 1 walks, 3 runs |
| `ped:attack(ped)`, `ped:flee(ped)` | without a ped: you |
| `ped:wander()`, `ped:stop()` | |
| `ped:handsUp(seconds)` | |
| `ped:enter(vehicle, seat)` | at once; seat 0 is the driver's (without a number: beside the driver) |
| `ped:vehicle()` | what they're in, or nil (works on you too) |

**Vehicles**

| Call | |
| --- | --- |
| `car:repair()` | |
| `car:paint("#2E8B3D")` | |
| `car:setSpeed(speed)` | below 0 is backwards |
| `car:engine(on)` | |
| `car:driver()` | the ped at the wheel, or nil |
| `car:drive(x, y, z, speed)` | its driver takes it there (needs a driver who isn't you) |

## The world

| Call | What it does |
| --- | --- |
| `blunt.world.time()`, `blunt.world.setTime(hour, minute)` | the game's clock |
| `blunt.world.setWeather(name)` | a name from BluntMenu's Weather page; returns false if there's none like it |
| `blunt.world.setGravity(level)` | `"normal"`, `"low"`, `"very low"` or `"off"` |
| `blunt.world.gameSpeed(speed)` | 0.1 (slow motion) to 1; without a number, returns it |
| `blunt.world.explosion(x, y, z, power)` | power 0 to 3 |
| `blunt.world.fire(x, y, z, seconds)` | up to 30 seconds |
| `blunt.world.ground(x, y, z)` | the height of the ground below that place |
| `blunt.world.distance(x1, y1, z1, x2, y2, z2)` | metres |

Explosions and fires together: 10 a second at most.

## Drawing

Only inside `blunt.onDraw`, every frame anew. The screen goes from 0 to 1: `0.5, 0.5` is its middle.

| Call | What it draws |
| --- | --- |
| `blunt.draw.text(text, x, y, size, colour, align)` | `size` is a part of the screen's height (0.018 is normal), `align` is `"left"`, `"center"` or `"right"` |
| `blunt.draw.rect(x, y, width, height, colour)` | a box, from its top left corner |
| `blunt.draw.line3d(x1, y1, z1, x2, y2, z2, colour, width)` | a line in the world |
| `blunt.draw.ring(x, y, z, radius, colour)` | a flat ring in the world |
| `blunt.draw.label(x, y, z, text, colour)` | text at a place in the world |

A colour is `"#RRGGBB"`, or `"#RRGGBBAA"` with how solid it is at the end. A script can draw 400 things a frame.

## BluntMenu's own options

- `blunt.option.set(page, label, on)` flips one of the menu's switches.
- `blunt.option.press(page, label)` presses one of its buttons.

Both take the English page title and label as the menu shows them, and return false if there is no such option:

```lua
blunt.option.set("Self", "God Mode", true)
```

These options stay as you leave them when your script stops; put them back in `blunt.onStop` if you want that. Options that
unload, reload, reset, delete, install or update something, and the Workshop, addon and Lua pages, are out of reach.

## Limits, and what a script can't do

A script gets the `blunt` table and the harmless part of Lua 5.4: `string`, `table`, `math`, `utf8`, `coroutine`, and
basics like `pairs`, `pcall` and `load`. There are **no files, no internet, no programs, no `require`, and no direct game
natives**: `io`, `os`, `debug` and `package` don't exist. `blunt.save` is the only thing that writes to disk, apart from the log.

A script from a stranger still plays with your game: it can spawn, blow up, teleport you and press menu options. If you
don't like what one does, switch it off.

| What | Most |
| --- | --- |
| Time for one call | about a quarter of a second (a second while the file loads) |
| Time a frame | a script that keeps taking over 12 ms a frame is stopped |
| Memory | 32 MB |
| Spawned things alive | 30 a script, 8 being made at once |
| Menus, rows in a menu | 64, 300 |
| Timers; things waiting | 200; 200 |
| File size; scripts | 512 KB; 40 |

When a script stops, for whatever reason, BluntMenu removes what it spawned and puts back the run speed, gravity, game
speed and weather if the script changed them. The time of day, weapons, paint and menu options stay.

Also not available: `collectgarbage`, `string.dump`, `__gc`, compiled Lua files, and `table` functions on tables with `__len`.

## When it doesn't work

An error stops only that script. **Lua Menus** shows it as *Stopped*; its description has the file, the line and the reason,
and so does BluntMenu's log. Fix the file and press **Reload Scripts**.

| It says | It means |
| --- | --- |
| `attempt to index a nil value` | the thing isn't there. `blunt.player.vehicle()` is nil on foot: check with `if car then` |
| `blunt.wait works only in a function run with blunt.start` | put the code in `blunt.start(function() ... end)` |
| `blunt.draw works only in a function given to blunt.onDraw` | drawing has to be done every frame, from there |
| `it took too long (an endless loop?)` | a loop never ends. Use `blunt.wait` in a `blunt.start` function |
| `calling 'button' on bad self` | `menu.button(...)` with a dot: it's a colon, `menu:button(...)` |
