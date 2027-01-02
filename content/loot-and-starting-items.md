# Loot and starting items

[Back to the guide index](../README.md)

Add `loot` to `mod.json` to put an item in a chest. Add `startingItems` to grant items once per character in solo play or to the co-op host.

## Example

```json
{
  "loot": [
    {"chest": "common_chest", "item": "field_tonic__tonic", "count": 1, "chance": 0.15}
  ],
  "startingItems": [
    {"item": "field_tonic__tonic", "count": 1}
  ]
}
```

## Fields

For both lists, set `item` to an [item ID](../names/items.md). See [mod.json](../getting-started/mod-folder.md) for which items you can use and [Limits](../getting-started/limits.md#recipes-and-distribution) for counts and chances.

Set `chest` to a chest name. A `chance` of 0.15 means 15%. The host rolls the mod entries in list order in addition to the chest's usual loot. See [chest IDs](../names/chests.md).

Each eligible character receives a mod's starting items once, on their first load with that mod. This includes existing characters. A grant can put a character over the pickup weight limit.

## Common mistakes

Test grants in solo play or as the co-op host. Guests and dedicated server players do not receive them. Use each item only once per chest or starting-item list.
