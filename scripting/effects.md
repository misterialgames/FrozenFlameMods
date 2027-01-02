# Data effects

[Back to the guide index](../README.md)

Use data effects for a fixed effect from a consumable or an always-on effect for every player. Use [Lua](lua.md) when a consumable's effect depends on the drinker's current stats.

## Example

This example multiplies the `MovementSpeed` attribute by 1.1 for 30 seconds. Put this object in the item row's `effect` field.

```json
{
  "duration": 30,
  "attributes": {"MovementSpeed": {"multiply": 1.1}}
}
```

## Fields

Use the `temporary` consumable template. Set either `effect` or `script` next to `template` and `fields`.

| Field | Value |
| --- | --- |
| `duration` | Required. Duration in seconds. |
| `attributes` | Map of [writable attribute names](../names/effect-targets.md#read-and-change) to a change. Use exactly one numeric operation per attribute. `multiply` scales the value and `add` adds to it. |
| `bones` | Map of [bone names](../names/effect-targets.md#player-bones) to a number for uniform scaling or an object with numeric `x`, `y`, and `z` scales. |

A new effect replaces an older one that shares a target. Effects end when their time runs out or the player dies.

## Always-on player effects

Use the `player_effects` table in a JSON file under `data`. Give each row an `id` and an `effect` with `attributes`, `bones`, or both. Leave out `duration`.

This is `data/player_effects.json` from Chibi (Example), version 2.0.0. It scales every player's head to 1.9 times its normal size.

```json
{
  "table": "player_effects",
  "rows": [
    {
      "id": "chibi__head",
      "effect": {"bones": {"head": 1.9}}
    }
  ]
}
```

Every player on the server gets the effect while the mod is active. If two mods change the same target, the lower mod in the list wins. A timed mod effect on the same target takes over until it ends.

A mod that only adds always-on player effects leaves no mod requirement in the world save.

## Common mistakes

Include at least one bone or attribute change. Use each target once and use finite numbers. Check the [effect limits](../getting-started/limits.md#effect-values) for ranges and timed durations, including the combined scale of parent and child bones.

## Next

See [Lua scripts](lua.md).
