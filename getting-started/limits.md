# Limits

[Back to the guide index](../README.md)

Check these limits before sharing a mod. For example, an item icon must fit both the pixel and file-size limits.

## IDs and file rules

Use lowercase letters, digits, and single underscores for mod IDs, new row suffixes, gameplay script names, and the HUD entry script name. Start with a letter or digit. Join a mod ID and a new row suffix with two underscores, as in `my_tonic__tonic`.

Keep stock IDs in their original spelling and keep your own item IDs stable. Avoid a leading underscore on the mod folder. Keep files inside the mod folder. Do not use symbolic links or junctions.

## Files and rows

- Mod name up to 128 characters.
- Description or text value up to 1,024 characters.
- Up to 16 tags of 32 characters each.
- Up to 64 eligible mod folders per source.
- Up to 16 data files and script references combined per mod.
- Up to 256 rows per mod and 2,048 across active mods. Shop offers, chest drops, and starting items count as rows.
- Up to 128 KiB per JSON file.
- Up to 32 MiB per Steam Workshop item.

## Images

- Up to 64 image references across active mods, including repeats of the same PNG.
- Item icons and HUD images in `addonImages` up to 512 by 512 pixels and 512 KiB.
- Menu images declared in `menuImages` up to 2,048 by 2,048 pixels and 4 MiB each. Use up to two per mod and four across active menu mods.
- In the next build, a PNG loaded by name in a [Lua widget](../scripting/widgets.md#pictures-materials-and-fonts) can also be up to 2,048 by 2,048 pixels and 4 MiB. Each script tracks up to 64 picture requests and 64 game asset requests. Active HUD and menu pictures and game assets share a 256 MiB memory budget.
- Skin textures up to 1024 by 1024 pixels and 2 MiB.
- Thumbnails up to 1024 by 1024 pixels and under 1 MB.

## Models

- One mesh per model, up to 8 MiB per file and 32 MiB across active mods.
- Up to 16,000 vertices, 24,000 triangles, and 256 nodes per model.
- Up to four materials and four embedded PNG textures per model.
- Each model PNG can be up to 1024 by 1024 pixels and 2 MiB. Embedded model textures have a combined budget of 33,554,432 pixels across active mods.
- Up to four bone weights per vertex for armour. Weapon reach is limited by the template.
- Equipment model coordinates can extend up to 2.1 m from the origin along each axis.

## Decoration models

For `Structure_Claypot`, each `BoxCm` dimension can be 5 to 250 cm. `Durability` can be 1 to 1,000. The model coordinates can extend up to 2.5 m from the origin along each axis.

## Equipment stats

Set these values in the row's `fields`.

| Field | Range | Used by |
| --- | --- | --- |
| `Weight` | 0 to 100 | Weapons, tools, and armour |
| `Durability` | 1 to 100,000 | Weapons, tools, and armour |
| `DamageMin` and `DamageMax` | 0 to 10,000 | Weapons and tools |
| `Defence` | 0 to 10,000 | Armour |

Keep `DamageMin` at or below `DamageMax`.

## Recipes and distribution

- Up to 12 ingredients per recipe, with 1 to 100 of each.
- For shop offers, chest drops, and starting items, use a whole count from 1 to the item's stack limit.
- Up to 100,000 Flame per shop offer.
- Chest drop chance must be greater than 0 and at most 1.

## Lua

Each potion or gameplay script uses one Lua file. It can be up to 32 KiB and has no `require`.

Limits per call:

- Up to 512 KiB of Lua memory per call.
- Up to 100,000 instructions and 250 ms per call, shared by the file and the handler.
- Up to 96 fields in a Lua effect table, including nested keys.

## HUD Lua

The widget, input, and execution limits below are for the next 0.83 build. Older 0.83 builds allow one Lua file of up to 32 KB per HUD mod. The Lua source limits also cover [main menu mods](../scripting/menu.md). Both types of mod can [load modules](../scripting/hud.md#load-lua-modules-with-require) with `apiVersion: 1`.

| Limit | Value |
| --- | --- |
| Lua files and directories | Up to 64 Lua files and 64 directories per mod. The directory count includes `scripts` itself. |
| Combined Lua source | 1 MiB per mod, including the entry script and unused modules |
| Lua memory | 16 MiB per HUD mod and 128 MiB across active HUD mods |
| UI nodes | 512 per mod and 2,048 across active mods |
| Setting names and text values | Measured in UTF-8 bytes |
| Setup | 300,000 instructions, a 1,500 ms Lua safety deadline, and 16,384 request fields |
| Each callback | 200,000 instructions, 10 ms of Lua time, a 50 ms total deadline, and 4,096 request fields |
| Widget tree depth | 12 |
| Grid extent | Up to 256 cells per axis, including a widget's span |
| Entries per property array | 256 |
| Widget text and font size | Up to 4,096 UTF-8 bytes of text. Font size 1 to 96 |
| Input subscriptions | 512 per script |
| Pending UI input events | 128 per script |

See [the Lua guide](../scripting/lua.md#differences-from-standard-lua) for how code counts toward the time and instruction limits. The [print limits](../scripting/lua.md#debug-with-print) apply to item, HUD, and menu scripts.

## Effect values

- 1 to 3600 seconds per temporary effect.
- Up to 20 target changes per effect.
- Bone scales, combined bone scales, and attribute multipliers from 0.1 to 5.
- Additive attribute changes from -1000 to 1000.

## Common mistakes

Count script references alongside data files. Count image references even when they point to the same file.

## Next

See [Steam Workshop](workshop.md).
