# Lua scripts

[Back to the guide index](../README.md)

Use Lua when a temporary consumable needs to choose an effect based on the drinker's stats. Use a [data effect](effects.md) for fixed changes. For scripts that draw or change the interface, see [HUD mods](hud.md).

A script can read the drinker's attributes and request one temporary effect that changes their attributes or body scales. It has no access to other players, inventory actions, the world, files, or the network.

## Available Lua functions

These features need the latest 0.83 build. Mods can use most of the Lua 5.3 standard library. This includes `string`, `table`, `math`, `utf8`, and `coroutine`. The base functions include `pcall`, `xpcall`, metatable functions, and `load`. The available time functions are `os.time`, `os.date`, `os.clock`, and `os.difftime`.

## Differences from standard Lua

- HUD and menu scripts keep their state while they run. Item scripts start fresh on the host or server for each use.
- Use local variables and functions. Only item handler functions such as `on_use` may be defined as globals. Reading an unknown global raises an error. `pairs(_G)` does not list the libraries.
- Mods have no access to native libraries, `io`, `package`, `debug`, `loadfile`, `dofile`, `string.dump`, or other `os` functions. Metatables cannot use `__gc`.
- HUD and menu scripts can [load modules](hud.md#load-lua-modules-with-require) from their own `scripts` folder during setup. `load` accepts text or a function that returns pieces of text. It refuses compiled chunks.
- Ordinary errors can be caught with `pcall` or `xpcall`. Time and instruction limits end the call even inside a protected call or coroutine. Long pattern searches and large sorts count toward those limits.
- Each script has its own `math.random` sequence. The same seed repeats the sequence in the game. The numbers can differ from standard Lua.

## Debug with print

Use `print` to see values while your script runs. Each call writes a line labelled with your mod's name to `Mods/Mods.log`. Output is limited to 512 bytes per line, 100 lines per second per mod, and 4 MB per session. The log tells you when lines were dropped.

Put these lines inside Field Tonic's `on_use` handler to see the duration it picks.

```lua
local health = ctx:get("Health", "fraction")
local seconds = health < 0.5 and 120 or 60
print("Health fraction:", health, "Duration:", seconds)
```

## Example

Save the script as plain UTF-8 text without a byte order mark in the mod's `scripts` folder. Use its filename without `.lua` in the `script` field of a `temporary` consumable row. See [the item row rules](effects.md#fields).

This is `data/item.json` from Field Tonic (Example), version 2.0.0. Its `script` value points to `scripts/tonic.lua`.

```json
{
  "table": "consumables",
  "rows": [
    {
      "id": "field_tonic__tonic",
      "template": "temporary",
      "script": "tonic",
      "fields": {
        "Name": "tonic_name",
        "Description": "tonic_description",
        "Icon": "tonic.png",
        "CraftRecipe": [
          {
            "id": "Ingredient_T0_Apple",
            "count": 2
          },
          {
            "id": "Ingredient_T0_Mushroom_01",
            "count": 1
          }
        ]
      }
    }
  ]
}
```

The tonic multiplies movement speed by 1.4 for 60 seconds. If the drinker is below half health when they use it, the effect lasts 120 seconds.

```lua
function on_use(ctx)
    local duration = 60
    if ctx:get("Health", "fraction") < 0.5 then
        duration = 120
    end
    ctx:effect({duration = duration, attributes = {MovementSpeed = {multiply = 1.4}}})
end
```

## When scripts run

The game compiles scripts when the mod loads. When a player uses the potion, the game runs the file and calls `on_use(ctx)` once for that use. In co-op the host runs it, even when a guest drinks the potion. On a dedicated server the server runs it.

The game ignores the handler's return value. The game checks the entire effect request before applying it.

## Fields and context functions

These functions are available in `on_use`. Call them with a colon.

| Call | Arguments and result |
| --- | --- |
| `ctx:get(name)` | Takes an attribute name as a string and returns its final value, including modifiers. |
| `ctx:get(name, "final")` | Same as omitting the mode. |
| `ctx:get(name, "actual")` | Returns the current value, such as remaining health. |
| `ctx:get(name, "fraction")` | Returns actual divided by final, clamped from 0 to 1. The final value must be finite and greater than zero. |
| `ctx:effect(effect)` | Takes one effect table and returns no values. Call it exactly once per use. |

Use a name from the [effect targets](../names/effect-targets.md) when reading an attribute. An unknown name, a stat unavailable on this player, an invalid mode or a non-finite result raises an error. A malformed effect or a second effect request also fails the use.

### Effect table

Pass `ctx:effect` a table with the same [fields as a data effect](effects.md#fields). Use only string keys, finite numbers, and nested tables. See the [effect value ranges](../getting-started/limits.md#effect-values) and [Lua limits](../getting-started/limits.md#lua).

## Common mistakes

For startup errors, select the mod in **Mods** to see which file to fix. If a script stops during play, **Mods** shows that it stopped. The error and line number are in `Mods/Mods.log`. For a co-op or dedicated server error, check the log in the host's or server's `Mods` folder. Syntax errors can include the script name and line number.

| Error | What to check |
| --- | --- |
| Cannot read the script or save it as plain UTF-8 | Check the filename, file size, and encoding. Use a regular file with text and no byte order mark. |
| Syntax error or missing `on_use` | Fix the indicated line. Define `function on_use(ctx)` in the file. |
| `global is unavailable in mod scripts` or `global write refused, use local for variables` | Check the name against the available functions. Declare variables and helpers with `local`. |
| Unknown or unavailable attribute or invalid mode | Check the exact target name, the read mode, and whether the drinker has that attribute. |
| `missing ctx:effect request`, `only one effect per use`, or an invalid effect | Call `ctx:effect` once. Check every field, value range, and target. |
| Memory or effect table limit, `Lua instruction limit exceeded`, or `Lua deadline exceeded` | Reduce allocations, shorten loops, or pass a smaller table to `ctx:effect`. |

A runtime error prevents the effect from applying. The failed script is skipped for the rest of that session. Fix the script and restart the game or server before trying again.
