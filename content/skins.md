# Equipment skins

[Back to the guide index](../README.md)

Recolour an existing weapon, tool, or piece of armour, or give it a new model. These changes are personal. Damage, defence, and reach stay the same. Other players can join without the skin.

## Example

Trail Gear (Example) recolours the Ragged Pants and gives the Stone Sword a new texture and model in the same row. See `Mods/_Examples/trail_gear/data/equipment_skins.json`.

```json
{
  "table": "equipment_skins",
  "rows": [
    {
      "id": "ClothPants_A",
      "texture": "trail_pants.png"
    },
    {
      "id": "WoodenSword_W",
      "texture": "trail_sword.png",
      "model": {
        "file": "worn_sword.glb"
      }
    }
  ]
}
```

## Fields

| Field | What it is for |
| --- | --- |
| `id` | Stock item ID from the [71 equipment IDs](../names/tables.md#skin-slots). |
| `texture` | PNG filename in `images`. |
| `model` | Object with one field, `file`, giving the GLB filename in `models`. |

Set `texture`, `model`, or both. Put both in the same row when they use the same ID. Bows support recolours.

## Common mistakes

Use a model for the right kind of equipment. Use the stock UV layout when recolouring a stock model. Keep the sword texture's alpha mask. Check the [texture limits](../getting-started/limits.md#images).

## Next

See [3D models](models.md).
