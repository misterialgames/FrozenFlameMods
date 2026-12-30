# Limits

[Back to the guide index](../../README.md)

Check these limits before sharing a mod. For example, an item icon must fit both the pixel and file-size limits.

## IDs and file rules

Use lowercase letters, digits, and single underscores for mod IDs, new row suffixes, and Lua filenames before the extension. Start with a letter or digit. Join a mod ID and a new row suffix with two underscores, as in `my_tonic__tonic`.

Keep stock IDs in their original spelling and keep your own item IDs stable. Avoid a leading underscore on the mod folder. Keep files inside the mod folder and avoid linked files or folders.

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
- Item icons up to 512 by 512 pixels and 512 KiB.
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

- Up to 32 KiB of source per Lua file.
- Up to 512 KiB of Lua memory per call.
- Up to 100,000 instructions and 250 ms per call, shared by the file and the handler.
- Up to 96 fields in a Lua effect table, including nested keys.

## Effect values

- 1 to 3600 seconds per temporary effect.
- Up to 20 target changes per effect.
- Bone scales, combined bone scales, and attribute multipliers from 0.1 to 5.
- Additive attribute changes from -1000 to 1000.

## Common mistakes

Count script references alongside data files. Count image references even when they point to the same file.

## Next

See [Steam Workshop](workshop.md).
