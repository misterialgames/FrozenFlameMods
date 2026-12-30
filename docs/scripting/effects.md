# Data effects

[Back to the guide index](../../README.md)

Use a data effect when a consumable always applies the same changes. Use [Lua](lua.md) when the effect depends on the drinker's current stats.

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

## Common mistakes

Include at least one bone or attribute change. Use each target once and use finite numbers. Check the [effect limits](../getting-started/limits.md#effect-values) for durations and ranges, including the combined scale of parent and child bones.

## Next

See [Lua scripts](lua.md).
