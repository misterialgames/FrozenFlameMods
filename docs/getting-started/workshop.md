# Sharing on Steam Workshop

[Back to the guide index](../../README.md)

Share a mod from Windows with the Workshop uploader. In the game folder, `WorkshopUploader` sits next to `Mods`. Keep `WorkshopUploader.exe`, `steam_api64.dll`, `steam_appid.txt`, and `policy.json` together in that folder.

## Before you upload

Test your mod in the game first. For a gameplay mod, check that a guest with the same mods can join. Sign in to Steam with your own account.

To share a copy of a shipped example, move the copy outside `_Examples` and give it a new mod ID.

## Publish your mod

1. Open `WorkshopUploader.exe`.
2. Next to **Mod folder**, select **Browse** and choose the folder that contains your `mod.json`.
3. Choose `thumbnail.png` and select the tags that describe your mod.
4. Enter a **Title** and **Description** for Steam. New items start with **Private** visibility.
5. Click **Upload** and confirm.

See [image limits](limits.md#images) for the thumbnail. Only the categories you select are sent to Steam. See [mod tags](mod-folder.md#tags) for the built-in categories.

## Common mistakes

If a file check fails, the tool tells you what to fix and where.

If Steam asks you to accept the Workshop agreement, follow the link. Your item stays hidden until you accept. Once you accept, the same upload can go live.

## Update your mod

To update the same item, raise the version in `mod.json` and upload from the folder with the uploader's `workshop.json` file. Leave **Title** and **Description** blank and choose **Keep current** to preserve the Steam text and visibility. You can add a **Change note**.
