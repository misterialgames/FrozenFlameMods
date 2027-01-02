# Your first mod in six steps

[Back to the guide index](../README.md)

Make a copy of Field Tonic (Example) and change the recipe from two apples to one.

1. From the game's `Mods/_Examples` folder, copy `field_tonic` into `Mods` as `my_tonic`. To find `Mods`, select **Open Folder** in the game's **Mods** menu.
2. In the copy's `mod.json`, set `id` to `my_tonic` and give it a new `name`. Change each `item` value in that file to `my_tonic__tonic`.
3. In `data/item.json`, change the row ID to `my_tonic__tonic`. In `data/recipe.json`, change the row ID to `my_tonic__recipe` and `fields.Item` to `my_tonic__tonic`.
4. In `data/item.json`, change the apple count in `CraftRecipe` from 2 to 1.
5. In **Mods**, select **Refresh**, select **Enable** on your copy, and restart the game.
6. Gather one apple and one Noble Mushroom, then craft the tonic by hand.

## Common mistakes

Keep the icon and English text files in the copy. If the recipe is missing from hand crafting, check that `fields.Item` matches the tonic's new row ID.

## Shipped examples

Find these in `Mods/_Examples`. Enable an example in **Mods** and restart to try it. To edit one, copy it into `Mods` and give the copy a new ID.

| Folder | Name in Mods | What it shows |
| --- | --- | --- |
| `trail_gear` | Trail Gear (Example) | Blue Ragged Pants and a weathered red Stone Sword |
| `broken_helmet` | Broken Helmet (Example) | A helmet you can craft by hand from 3 Stone and 4 Fiber |
| `worn_sword` | Worn Sword (Example) | A sword you can craft or find in common chests |
| `bedside_table` | Bedside Table (Example) | A craftable decoration with a model and blueprint |
| `field_tonic` | Field Tonic (Example) | A [Lua speed tonic](../scripting/lua.md#example) with a recipe, shop offer, chest drop, and starting grant |
| `chibi` | Chibi (Example) | An [always-on effect](../scripting/effects.md#always-on-player-effects) that gives every player a big head |
| `dps_meter` | DPS Meter (Example) | A [HUD strip below chat](../scripting/hud.md#shipped-examples) that tracks damage and fight time |
| `health_bar_style` | Health Bar Style (Example) | A [HUD mod](../scripting/hud.md#shipped-examples) that replaces the health bar and moves the compass and hotbar |

## Next

See [Mod folder and mod.json](mod-folder.md).
