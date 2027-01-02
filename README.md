# Frozen Flame mods

A challenging exploration and survival adventure, set in the dying world of Dragons. Only those who harness the power of Frozen Flame have the means to survive the harsh conditions of the realm and able to muster the strength to cleanse it for good.

These guides and name lists are for players who install mods and people who make them. Mods require version 0.83 or later.

[Frozen Flame on Steam](https://store.steampowered.com/app/715400/) | [Steam Workshop](https://steamcommunity.com/app/715400/workshop/)

## Play with mods

### Install mods

**From Steam Workshop.** Subscribe to the mod and wait for Steam to download it.

**From a folder.** In the game's main menu, open **Mods** and select **Open Folder**. Unpack the mod into its own folder with `mod.json` directly inside it, for example `Mods/my_tonic/mod.json`. Select **Refresh**.

### Enable, order, and restart

Open **Mods** and select **Enable** on the mod. Enabled mods appear above available mods. Use **Move Up** or **Move Down** to change the order. If two mods change the same field, the lower one wins.

The game saves changes as you make them. Restart after changing the selection, load order, or mod files.

### Update and remove mods

For Workshop updates, let Steam finish downloading. For a mod installed from a folder, back up the old copy and replace it with the new version in the same folder.

Back up your worlds and characters before changing mods. Keep a separate copy of your mods before uninstalling or verifying the game in Steam.

- **Disable** turns off one mod. **Reset All** turns off all mods after you confirm. Both keep the files.
- **Uninstall** asks you to confirm before unsubscribing from a Workshop mod. Steam removes the files after you quit.

Items from a missing mod are kept in the save and can return when its item data is restored.

### Co-op

Guests need the host's gameplay mods with matching versions, data, scripts, and load order. New equipment and equipment stat changes count as gameplay. Personal HUD mods, equipment skins, and edits to stock item names, descriptions, or icons do not affect joining.

If you are missing a gameplay mod or have a different version, the game lists the mods and their sizes and asks before downloading. It uses Steam when the matching Workshop version is available. Otherwise, it can download the host's copy. Only download from hosts you trust. You can cancel and return to the main menu.

After a successful download, the game loads the mods and joins the host. It keeps the downloaded copies separate from your installed mods and leaves your copies unchanged. When you leave, the game tries to restore your mods. Restart the game if prompted to restore them.

Only co-op hosts can send their mod files. For dedicated servers, follow any Steam Workshop download and restart prompts.

If the gameplay mods recorded in a saved world differ from the active list, the game shows the differences before you continue.

### Dedicated servers

See the [dedicated server repository](https://github.com/misterialgames/FrozenFlameServer) for server setup.

Start the server once if `GameUserSettings.ini` does not exist yet. Stop the server before editing it.

The default settings file is under the server install:

- Windows: `FrozenFlame/Saved/Config/WindowsServer/GameUserSettings.ini`
- Linux x64: `FrozenFlame/Saved/Config/LinuxServer/GameUserSettings.ini`

Copy mod folders into `Mods` beside the server launcher. In `GameUserSettings.ini`, add one `Enabled=mod_id` line per mod under `[FrozenFlame.Mods]`. Put the lines in load order. Start the server again.

```ini
[FrozenFlame.Mods]
Enabled=my_tonic
```

### Troubleshooting

- **The mod is missing from the list.** Check the [folder layout](getting-started/mod-folder.md). Select **Refresh**.
- **A mod will not load.** Select it in **Mods** to see which file to fix. Read the details in `Mods/Mods.log`. A fresh log starts with the first mod error or Lua `print` output of each run. On a dedicated server, check `Mods/Mods.log` in the server's `Mods` folder. Restart after fixing the file.
- **Waiting** or **Downloading.** Give Steam time to finish the download.
- **Restart.** Restart the game to load the mod.
- **Warning.** The mod loads with the template appearance for a model that could not be displayed. Select the row for details, then check the [model format](content/models.md) and [limits](getting-started/limits.md).
- **An edit has no effect.** Check the [load order](#enable-order-and-restart).
- **A guest cannot join.** Check the [host's gameplay mods](#co-op). If a saved world reports missing mods, see [updating and removing mods](#update-and-remove-mods).

## Make mods

1. [Make your first mod](getting-started/first-mod.md). Change the recipe in a shipped example.
2. [Set up a mod folder](getting-started/mod-folder.md) and check the [limits](getting-started/limits.md).
3. Add [items and recipes](content/items-and-recipes.md), [equipment skins](content/skins.md), [3D models](content/models.md), or [decorations](content/decorations.md).
4. Add [shop offers](content/shops.md) or set up [loot and starting items](content/loot-and-starting-items.md).
5. Add [timed or always-on effects](scripting/effects.md), write a [Lua consumable effect](scripting/lua.md), or customise the [HUD](scripting/hud.md) or [main menu](scripting/menu.md) with [widgets, pictures, and input](scripting/widgets.md).
6. Look up [item IDs](names/items.md), [tables and templates](names/tables.md), [merchants](names/merchants.md), [chests](names/chests.md), or [effect targets](names/effect-targets.md).
7. [Test and publish on Steam Workshop](getting-started/workshop.md).
