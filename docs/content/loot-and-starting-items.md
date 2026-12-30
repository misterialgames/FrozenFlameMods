# Loot and starting items

[Back to the guide index](../../README.md)

Add `loot` to `mod.json` to put an item in a chest. Add `startingItems` to give the world owner an item when they create a character.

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

The world owner receives each grant once when creating a character, including when hosting co-op. The game tries grants in list order after the usual starting items. It skips an item already in the bag or a grant that would exceed the bag or weight limit.

## Common mistakes

Try a starting item with a new character as the world owner. Existing characters, guests, and dedicated server players receive no grant. Use each item only once per chest or starting-item list.
