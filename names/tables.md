# Table, template, and skin names

[Back to the guide index](../README.md)

Look up names for data rows and skins. See [merchant IDs](merchants.md) for shop offers and [chest IDs](chests.md) for loot.

## Example

Use `consumables` as the table and `restorative` as the template for a healing potion.

## Tables

| ID | Fields | Templates |
| --- | --- | --- |
| `armor` | CraftRecipe, Defence, Description, Durability, Icon, Name, Weight | Stock armour IDs under [Skin slots](#skin-slots). Helmets based on `ClothHelmet_A` appear in the Basic crafting group. Helmets based on `LeatherHelmet_A` appear in Mastery. |
| `carpentry` | Item | none |
| `consumables` | CraftRecipe, Description, Icon, Name | restorative, temporary (effect or script) |
| `decoration_blueprints` | LinkedRecipe | `Blueprint_DecorItem_ClayPot` |
| `decoration_items` | Construction, CraftRecipe, Description, Icon, Name | `DecorItem_ClayPot` |
| `decorations` | Durability, bCanBeBaseForOtherConstructions, bCanBePlacedOnOtherConstructions, bContinuousPlacement, bInteriorOnly, bRequiresAllowSentinel, bRequiresFoundation | `Structure_Claypot` (model) |
| `hand_crafting` | Item | none |
| `player_effects` | `id`, `effect` | none |
| `weapons` | CraftRecipe, DamageMax, DamageMin, Description, Durability, Icon, Name, Weight | Stock weapon and tool IDs under [Skin slots](#skin-slots) |

Use `equipment_skins` for [personal skins](../content/skins.md). Of the item tables above, `consumables` also accepts edits to stock rows. See [Items and recipes](../content/items-and-recipes.md) for stock edits.

## Skin slots

Use these stock IDs in `equipment_skins` or as templates for new equipment.

| ID | English name |
| --- | --- |
| `BoneArmor_A` | Bone Armor |
| `BoneAxe_W` | Bone Axe |
| `BoneBoots_A` | Bone Boots |
| `BoneBow_RW` | Bone Bow |
| `BoneClub_W` | Bone Club |
| `BoneGloves_A` | Bone Bracers |
| `BoneGreatAxe_W` | Bone Greataxe |
| `BoneGreatSword_W` | Bone Greatsword |
| `BoneheadMask_A` | Bone Mask |
| `BoneHelmet_A` | Bone Helmet |
| `BonePants_A` | Bone Pants |
| `BonePick_W` | Bone Pickaxe |
| `BoneSpear_W` | Bone Spear |
| `BoneStaff_W` | Bone Staff |
| `BoneSword_W` | Bone Sword |
| `BoneTorch_W` | Bone Torch |
| `BubbleHelmet_A` | Bubble |
| `ChitinArmor_A` | Chitin Armor |
| `ChitinBoots_A` | Chitin Boots |
| `ChitinGloves_A` | Chitin Bracers |
| `ChitinHelmet_A` | Chitin Helmet |
| `ChitinPants_A` | Chitin Pants |
| `ClothArmor_A` | Ragged Robe |
| `ClothBoots_A` | Ragged Foot Wraps |
| `ClothGloves_A` | Ragged Hand Wraps |
| `ClothHelmet_A` | Ragged Bandana |
| `ClothPants_A` | Ragged Pants |
| `LeatherArmor_A` | Leather Armor |
| `LeatherBoots_A` | Leather Boots |
| `LeatherGloves_A` | Leather Gloves |
| `LeatherHelmet_A` | Leather Helmet |
| `LeatherPants_A` | Leather Pants |
| `MailArmor_A` | Ringed Armor |
| `MailBoots_A` | Ringed boots |
| `MailGloves_A` | Ringed armbands |
| `MailHelmet_A` | Ringed helmet |
| `MailPants_A` | Ringed Leggings |
| `MetalArmor_A` | Metal Armor |
| `MetalAxe_W` | Metal Axe |
| `MetalBoots_A` | Metal Boots |
| `MetalBow_RW` | Metal Bow |
| `MetalGloves_A` | Metal Gloves |
| `MetalGreatAxe_W` | Metal Battleaxe |
| `MetalGreatSword_W` | Metal Greatsword |
| `MetalHelmet_A` | Metal Helmet |
| `MetalMace_W` | Metal Mace |
| `MetalMask_A` | Countenance of the Keeper |
| `MetalPants_A` | Metal Pants |
| `MetalPick_W` | Metal Pickaxe |
| `MetalSpear_W` | Metal Spear |
| `MetalStaff_W` | Metal Staff |
| `MetalSword_W` | Metal Sword |
| `MetalTorch_W` | Metal Torch |
| `RawhideArmor_A` | Rawhide Armor |
| `RawhideBoots_A` | Rawhide Boots |
| `RawhideGloves_A` | Rawhide Gloves |
| `RawhideHelmet_A` | Rawhide Hat |
| `RawhidePants_A` | Rawhide Pants |
| `StrangerMask_A` | Cursed Warrior's Mask |
| `WoodenAxe_W` | Stone Axe |
| `WoodenBow_RW` | Wooden Bow |
| `WoodenClub_W` | Stone Club |
| `WoodenGreatAxe_W` | Stone Greataxe |
| `WoodenGreatSword_W` | Stone Greatsword |
| `WoodenPike_W` | Stone Pickaxe |
| `WoodenSpear_W` | Stone Spear |
| `WoodenStaff_W` | Wooden Staff |
| `WoodenSword_W` | Stone Sword |
| `WoodenTorch_W` | Wooden Torch |
| `ZombieIronBracelets_A` | Dark Bracers |
| `ZombieIronMask_A` | Dark Mask |

## Common mistakes

Copy stock IDs exactly as shown, including capital letters.

## Next

See [Merchant IDs](merchants.md).
