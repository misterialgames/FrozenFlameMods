# 3D models

[Back to the guide index](../../README.md)

Add a model to a new weapon, tool, or piece of armour. For a personal replacement of stock equipment, use [Equipment skins](skins.md).

## Examples

Worn Sword adds a new weapon with a model, recipe, and chest drop. This is `Mods/_Examples/worn_sword/data/sword.json`.

```json
{
  "table": "weapons",
  "rows": [
    {
      "id": "worn_sword__sword",
      "template": "WoodenSword_W",
      "model": {
        "file": "worn_sword.glb",
        "BladeTip": 129.9
      },
      "fields": {
        "Name": "worn_sword_name",
        "Description": "worn_sword_description",
        "Icon": "sword.png",
        "CraftRecipe": [
          {
            "id": "Flint_M",
            "count": 4
          },
          {
            "id": "Wood_M",
            "count": 2
          }
        ],
        "DamageMin": 8,
        "DamageMax": 11,
        "Weight": 22,
        "Durability": 70
      }
    }
  ]
}
```

Broken Helmet uses the same pattern for armour. Its model hides hair and beard on the broad body and hair on the slim body. See `Mods/_Examples/broken_helmet/data/helmet.json`.

```json
{
  "table": "armor",
  "rows": [
    {
      "id": "broken_helmet__helmet",
      "template": "LeatherHelmet_A",
      "model": {
        "file": "broken_helmet.glb",
        "BodyPartsToHide": [
          "Hair",
          "Beard"
        ],
        "FemaleBodyPartsToHide": [
          "Hair"
        ]
      },
      "fields": {
        "Name": "helmet_name",
        "Description": "helmet_description",
        "Icon": "helmet.png",
        "CraftRecipe": [
          {
            "id": "Leather_M",
            "count": 3
          },
          {
            "id": "Fabric_M",
            "count": 3
          },
          {
            "id": "Bones_M",
            "count": 2
          }
        ],
        "Defence": 3,
        "Weight": 6,
        "Durability": 120
      }
    }
  ]
}
```

## Fields

Put the GLB in `models`. Set `model.file` to its filename in the item row. Use a GLB 2 file with embedded PNG textures.

For a new weapon based on `WoodenSword_W`, `model.BladeTip` sets the distance from the grip origin to the tip in centimetres. The allowed range is 75% to 105% of the stock distance. Omit it to keep the template's reach.

For a new helmet based on `LeatherHelmet_A`, use `model.BodyPartsToHide` for the broad body and `model.FemaleBodyPartsToHide` for the slim body. Both lists accept `Hair`, `Beard`, and `EyeBrows`. Use these spellings in the JSON.

## Authoring the GLB

Use metres. In the exported file, +Y points up, +Z points forward, and X runs across the body. Bake object transforms into the mesh before export.

- Armour. Fit it to `human_skeleton_template.glb` from Broken Helmet in its rest pose. Bind a rigid helmet to the `head` joint with full weight. Keep the skeleton and inverse binds as supplied.
- Sword. Put the origin in the grip. Point the blade up along +Y and the guard across Z. Test it sheathed and in armed idle.
- Torch. Put the head about 63.5 cm above the grip, where the flame stays.

## Common mistakes

Check a helmet on both bodies. Bows only support texture changes. Check the [model limits](../getting-started/limits.md#models) before exporting.

Keep row IDs when updating the mod.

## Next

See [Decorations](decorations.md).
