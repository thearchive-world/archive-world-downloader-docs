---
title: Open an older download on Minecraft 26.1 or later with your inventory
description: "Keep your inventory, Ender Chest and mount when a download made on Minecraft 1.21.11 or older first opens on Minecraft 26.1 or later, and get them back if they are already gone."
---

The first open of an older download on Minecraft 26.1 or later loses your inventory, Ender Chest and the mount you were riding. The world itself is fine. [What gets downloaded](/concepts/what-gets-downloaded/#an-older-download-on-minecraft-261-or-later) covers the reason.

Follow these steps for a download made on Minecraft 1.21.11 or older with Archive World Downloader 1.3.0 or earlier. If you are not sure which version made yours, follow them anyway. If you have not opened it on 26.1 or later yet, start at [go back to the version that made the download](#go-back-to-the-version-that-made-the-download).

## If your inventory is already gone

You need a copy from before that first open. Close the world on 26.1 or later, then use whichever of these you have:

- If you have the `.zip` the mod wrote, go back to the Minecraft version that made the download. Open the [downloads screen](/reference/downloads-screen/#opening-it) and click **"⟲ Restore"** on the download's row. See [Restore a download you opened in singleplayer](/guides/restore-download/).
- If you clicked **"Create Backup and Load"** at that first open, use the backup Minecraft made. It is a `.zip` in the `backups` folder beside `saves`, and **"⟲ Restore"** does not see it. Close the game and move the upgraded folder out of `saves`. Then unzip the backup so the world's folder sits directly in `saves`. Do not unzip it over the upgraded folder: a mixed folder can refuse to open, or lose your items again, on 26.1 or later.
- If you kept a copy of the folder from before that open, such as the one still in another install's `saves`, use that copy.

With no copy, your items are gone from that world.

## Go back to the version that made the download

In the Minecraft version that made the download, do one of these:

- If you are finished adding to the download, open it once in singleplayer, then save and quit. After that the mod marks it **"Singleplayer"** and [blocks resuming it](/guides/restore-download/) by default.
- If you may want to add to it later, [resume it](/guides/resume-download/) with Archive World Downloader 1.4.0 or later. Click **"Stop Download"** while you are still on the server. The download saves the inventory and position you have at that moment. If its row on the [downloads screen](/reference/downloads-screen/) shows **"Partial"**, your items may not have been saved, so resume and stop it again.

Restoring a backup made before this step undoes it, so do this step again if you restore one.

Then open the download on Minecraft 26.1 or later. If the upgraded folder is still in that install's `saves`, move it out first.
