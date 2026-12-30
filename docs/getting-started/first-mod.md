# Your first mod in six steps

[Back to the guide index](../../README.md)

Make a copy of Field Tonic and change the recipe from four apples to three.

1. From the game's `Mods/_Examples` folder, copy `field_tonic` into `Mods` as `my_tonic`. To find `Mods`, select **Open Folder** in the game's **Mods** menu.
2. In the copy's `mod.json`, set `id` to `my_tonic` and give it a new `name`. Change each `item` value in that file to `my_tonic__tonic`.
3. In `data/item.json`, change the row ID to `my_tonic__tonic`. In `data/recipe.json`, change the row ID to `my_tonic__recipe` and `fields.Item` to `my_tonic__tonic`.
4. In `data/item.json`, change the apple count in `CraftRecipe` from 4 to 3.
5. In **Mods**, select **Refresh**, select **Enable** on your copy, and restart the game.
6. Pick up an apple to learn the recipe. Craft the tonic by hand with three apples, a full waterskin, and a Noble Mushroom. If you already discovered apples, check hand crafting.

## Common mistakes

Keep the icon and English text files in the copy. If the recipe is missing from hand crafting, check that `fields.Item` matches the tonic's new row ID.

## Shipped examples

Find these in `Mods/_Examples`. Enable an example in **Mods** and restart to try it. To edit one, copy it into `Mods` and give the copy a new ID.

| Folder | What it shows |
| --- | --- |
| `trail_gear` | Blue Leather Gloves and a red Stone Sword with a replacement model |
| `broken_helmet` | A helmet made from Nibbler Leather, Fabric, and Ancient Bones |
| `worn_sword` | Worn Sword, which you can craft or find in common chests |
| `bedside_table` | A craftable decoration with a model and blueprint |
| `field_tonic` | A healing potion with a recipe, shop offer, chest drop, and starting grant |
| `chibi` | A Lua potion that scales the drinker's head |
| `dps_meter` | A [HUD mod](../scripting/hud.md#shipped-examples) that tracks damage and fight time |
| `health_bar_style` | A [HUD mod](../scripting/hud.md#shipped-examples) that replaces the health bar and moves the compass and hotbar |

## Next

See [Mod folder and mod.json](mod-folder.md).
