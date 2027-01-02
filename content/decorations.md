# Decorations

[Back to the guide index](../README.md)

Add craftable decorations that players place from their bags. Copy the game's `Mods/_Examples/bedside_table` to start with a static model, a construction item, a blueprint, and a carpentry recipe.

## Example

With Bedside Table (Example) enabled, your character gets the blueprint on its first load in solo play or as the co-op host. Use the blueprint to learn the recipe, craft the table at a carpentry station, then place it on a floor.

The four files below go in `data`. The first three use stock items as templates.

### structure.json

```json
{
  "table": "decorations",
  "rows": [{
    "id": "bedside_table__structure",
    "template": "Structure_Claypot",
    "model": {"file": "bedside_table.glb", "BoxCm": [88, 89, 83]},
    "fields": {"Durability": 100}
  }]
}
```

### item.json

```json
{
  "table": "decoration_items",
  "rows": [{
    "id": "bedside_table__table",
    "template": "DecorItem_ClayPot",
    "fields": {
      "Name": "table_name",
      "Description": "table_description",
      "Icon": "bedside_table.png",
      "Construction": "bedside_table__structure",
      "CraftRecipe": [{"id": "Wood_M", "count": 3}]
    }
  }]
}
```

### blueprint.json

```json
{
  "table": "decoration_blueprints",
  "rows": [{
    "id": "bedside_table__blueprint",
    "template": "Blueprint_DecorItem_ClayPot",
    "fields": {"LinkedRecipe": "bedside_table__table"}
  }]
}
```

### recipe.json

```json
{
  "table": "carpentry",
  "rows": [{
    "id": "bedside_table__recipe",
    "fields": {"Item": "bedside_table__table"}
  }]
}
```

## Fields

| Field | What it does |
| --- | --- |
| `model.file` | Names the static GLB in `models`. |
| `model.BoxCm` | Sets the placement and collision box in centimetres, in width, depth, and height order. |
| `Durability` | Sets the maximum durability. Lowering it also caps the durability of tables already placed. |
| `Construction` | Points the item to the structure row it places. |
| `CraftRecipe` | Lists the materials required to craft the item. |
| `LinkedRecipe` | Points the blueprint to the item whose recipe it teaches. |
| `Item` | Adds the item to the carpentry station. |

Keep the example's image and text files. Its `mod.json` grants the blueprint through [starting items](loot-and-starting-items.md#fields). See the [table reference](../names/tables.md#tables) for the other structure fields and [Limits](../getting-started/limits.md#decoration-models) for the clay pot template.

## Common mistakes

glTF uses metres and Y up. X is width, Z is depth, and Y is height. Put the pivot at the centre of the footprint on the ground. Keep the lowest point at glTF Y = 0 and fit the mesh inside the box. If it does not fit, the game uses the template appearance.

The placement check allows a small clearance above the floor. The foundation check uses the stock template's footprint at the centre of the box. Removing the floor removes the table.

Keep the structure and item IDs unchanged when updating the mod. Placed tables survive saving. They stay hidden while the mod is off and return when it is enabled again. In co-op, players need the same model and box.

## Next

See [Shops](shops.md).
