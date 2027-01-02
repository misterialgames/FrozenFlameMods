# Shops

[Back to the guide index](../README.md)

Add `shopOffers` to `mod.json` to sell an item. See [merchant IDs](../names/merchants.md) for shops or [chest IDs](../names/chests.md) for loot.

## Example

Bonehead sells Field Tonic for 20 Flame in this example.

```json
{
  "shopOffers": [
    {"shop": "bonehead", "item": "field_tonic__tonic", "count": 1, "flame": 20}
  ]
}
```

## Fields

Use a [merchant ID](../names/merchants.md) in `shop` and an [item ID](../names/items.md) in `item`. See [mod.json](../getting-started/mod-folder.md) for which items you can use. See [offer limits](../getting-started/limits.md#recipes-and-distribution) for `count` and prices.

Use a positive whole Flame price, a barter price, or both. For barter, add a `barter` list with `id` and `count` in each entry. Use distinct known item IDs and positive whole counts.

## Common mistakes

Choose an item the shop does not already sell. Check that every barter item exists.

## Next

See [Loot and starting items](loot-and-starting-items.md).
