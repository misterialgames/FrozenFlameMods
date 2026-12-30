# Mod folder and mod.json

[Back to the guide index](../../README.md)

Each mod has its own folder under `Mods`. The game reads `mod.json` to identify the mod and find any shop offers, chest drops, or starting items.

A mod can use just `mod.json` if it contains at least one valid shop offer, chest drop, or starting item. Each entry can use a new item defined by the same mod or an available stock item. Entries cannot use quest items, editor-only items, other mods' items, or paid DLC items.

## Example

The shipped Field Tonic mod uses the first five files below. The last four paths show where other files go when a mod needs them.

For an example with a model and blueprint, see [Bedside Table](../content/decorations.md).

```text
Mods/field_tonic/
  mod.json                  Mod details and item distribution
  data/item.json            Item rows
  data/recipe.json          Crafting rows
  images/tonic.png          Item icon
  text/en.json              English text
  scripts/potion.lua        Optional Lua script
  models/item.glb           Optional model
  thumbnail.png             Optional Workshop preview
  workshop.json             Created by the Workshop uploader
```

This is Field Tonic's manifest. For the extra manifest fields used by personal HUD mods, see [HUD files and settings](../scripting/hud.md#files-and-settings).

```json
{
  "id": "field_tonic",
  "name": "Field Tonic",
  "author": "Misterial Games",
  "version": "1.1.0",
  "gameVersion": "0.83",
  "description": "Craft a healing tonic from four apples, a full waterskin and a mushroom. Find it in common chests or buy it from Woodhead.",
  "shopOffers": [
    {
      "shop": "woodhead",
      "item": "field_tonic__tonic",
      "count": 1,
      "flame": 20
    }
  ],
  "loot": [
    {
      "chest": "common_chest",
      "item": "field_tonic__tonic",
      "count": 1,
      "chance": 0.15
    }
  ],
  "startingItems": [
    {
      "item": "field_tonic__tonic",
      "count": 1
    }
  ],
  "tags": [
    "Items",
    "Crafting",
    "Loot and Shops"
  ]
}
```

## Fields

| Field | What it is for |
| --- | --- |
| `id` | Required. A stable ID used to identify the mod and prefix its new row IDs. |
| `name` | Required. The name players see in **Mods**. |
| `author` | Required. The name of the person or group who made the mod. |
| `version` | Required. The mod's version, such as `1.0.0`. |
| `gameVersion` | Required. The game version the mod is for, such as `0.83`. The game compares the first two version numbers. |
| `description` | Optional. A short description of what the mod does. |
| `tags` | Optional. A list of strings that describe the mod for players. |
| `shopOffers` | Optional. A list of [shop offers](../content/shops.md). |
| `loot` | Optional. A list of [chest drops](../content/loot-and-starting-items.md#fields). |
| `startingItems` | Optional. A list of [items for the world owner's new character](../content/loot-and-starting-items.md#fields). |

## Tags

Tags describe the mod. They do not affect joining.

| Tag | Use it for |
| --- | --- |
| Items | New items, including potions |
| Equipment | New weapons and armour |
| Decorations | Decorative objects |
| Skins | New looks for existing items |
| Crafting | Recipes |
| Loot and Shops | Drops and offers |
| Gameplay | Gameplay changes |

You can use other short tags within the [tag limits](limits.md#files-and-rows). Keep spaces inside a tag, away from its ends.

## Common mistakes

Keep `mod.json` at the top of the mod's own folder. Use the supported field names exactly. Follow the [ID and file rules](limits.md#ids-and-file-rules) when naming the folder and files.

## Next

See [Limits](limits.md).
