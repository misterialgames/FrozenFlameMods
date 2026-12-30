# Lua scripts

[Back to the guide index](../../README.md)

Use Lua when a temporary consumable needs to choose an effect based on the drinker's stats. Use a [data effect](effects.md) for fixed changes. For scripts that draw or change the interface, see [HUD mods](hud.md).

A script can read the drinker's attributes and request one temporary effect that changes their attributes or body scales. It has no access to other players, inventory actions, the world, files, or the network.

## Examples

Save the script as plain UTF-8 text without a byte order mark in the mod's `scripts` folder. Use its filename without `.lua` in the `script` field of a `temporary` consumable row. See [the item row rules](effects.md#fields).

This is the complete item data file from Chibi. Its `script` value points to `scripts/potion.lua`.

```json
{
  "table": "consumables",
  "rows": [
    {
      "id": "chibi__potion",
      "template": "temporary",
      "script": "potion",
      "fields": {
        "Name": "potion_name",
        "Description": "potion_description",
        "Icon": "potion.png",
        "CraftRecipe": [{"id": "Ingredient_T0_Apple", "count": 1}]
      }
    }
  ]
}
```

### Chibi

Scales the drinker's head to 1.9 times its size for 45 seconds.

```lua
function on_use(ctx)
    ctx:effect({duration = 45, bones = {head = 1.9}})
end
```

### Choose a scale based on health

This example checks the drinker's health when they use the potion. It applies a larger head scale below half health.

```lua
function on_use(ctx)
    local scale = 1.4
    if ctx:get("Health", "fraction") < 0.5 then
        scale = 1.9
    end
    ctx:effect({duration = 45, bones = {head = scale}})
end
```

## When scripts run

The game compiles scripts when the mod loads. When a player uses the potion, the game runs the file and calls `on_use(ctx)` once for that use. In co-op the host runs it, even when a guest drinks the potion. On a dedicated server the server runs it.

Each use starts with fresh Lua state. Use local variables and local helper functions. The handler's return value is ignored. The game checks the entire effect request before applying it.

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

## Available Lua features

Use core Lua syntax, including local variables, local functions, tables, arithmetic, comparisons, conditions, and bounded loops.

No standard global functions or libraries are loaded. This includes `print`, `pairs`, `ipairs`, `type`, `tonumber`, `pcall`, `math`, `string`, `table`, `io`, `os`, `package`, `debug`, and `require`. Define `on_use` while the file loads. Use local variables and functions in the rest of the script.

## Common mistakes

Select the mod in **Mods** and read its **Error** details. For a co-op or dedicated server error, check on the host or in the server log. Syntax errors can include the script name and line number.

| Error | What to check |
| --- | --- |
| Cannot read the script or save it as plain UTF-8 | Check the filename, file size, and encoding. Use a regular file with text and no byte order mark. |
| Syntax error or missing `on_use` | Fix the indicated line. Define `function on_use(ctx)` in the file. |
| `global is unavailable in mod scripts` or `global write refused, use local for variables` | Replace standard library calls with core Lua syntax. Declare variables and helpers with `local`. |
| Unknown or unavailable attribute or invalid mode | Check the exact target name, the read mode, and whether the drinker has that attribute. |
| `missing ctx:effect request`, `only one effect per use`, or an invalid effect | Call `ctx:effect` once. Check every field, value range, and target. |
| Memory or effect table limit, `Lua instruction limit exceeded`, or `Lua deadline exceeded` | Reduce allocations, shorten loops, or pass a smaller table to `ctx:effect`. |

A runtime error prevents the effect from applying. The failed script is skipped for the rest of that session. Fix the script and restart the game or server before trying again.
