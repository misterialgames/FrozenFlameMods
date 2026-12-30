# Items and recipes

[Back to the guide index](../../README.md)

Add craftable items or edit stock consumables with JSON data rows.

## Examples

This is Field Tonic's item row. Its recipe uses four apples, a full waterskin, and a Noble Mushroom.

```json
{
  "table": "consumables",
  "rows": [
    {
      "id": "field_tonic__tonic",
      "template": "restorative",
      "fields": {
        "Name": "tonic_name",
        "Description": "tonic_description",
        "Icon": "tonic.png",
        "CraftRecipe": [
          {
            "id": "Ingredient_T0_Apple",
            "count": 4
          },
          {
            "id": "Ingredient_T1_Liquid_WaterskinFull",
            "count": 1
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

Add a row in `hand_crafting` to offer the item in hand crafting. This is Field Tonic's `data/recipe.json`.

```json
{
  "table": "hand_crafting",
  "rows": [
    {
      "id": "field_tonic__recipe",
      "fields": {"Item": "field_tonic__tonic"}
    }
  ]
}
```

## Fields

Put each JSON file directly in `data`, with `table` and `rows` at the top level. `CraftRecipe` replaces the entire ingredient list. The [stock item ID reference](../names/items.md) pairs listed IDs with their English names.

Put PNG icons in `images` and give only the filename in `Icon`. Define the `Name` and `Description` keys in `text/en.json`. Put translations in `text/<language>.json`.

## Equipment templates

To add equipment, use `weapons` or `armor` and pick a stock ID of the same kind from the [equipment list](../names/tables.md#skin-slots). The new item inherits the template's look, stats, and moves. Set only what you want to change. See the [equipment stat limits](../getting-started/limits.md#equipment-stats).

## Common mistakes

Set `fields.Item` to your own item ID when making a copy. Use full item IDs for ingredients and outputs. Each ID must exist in the game, your mod, or an earlier mod. Hand crafting and carpentry recipes cannot produce paid DLC items.

To edit a stock consumable, use its ID without a `template` and include only the fields you want to change. To change the look of stock equipment, use [Equipment skins](skins.md). See [table and template names](../names/tables.md).

## Next

See [Equipment skins](skins.md).
