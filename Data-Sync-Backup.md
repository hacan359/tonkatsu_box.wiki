# Data, Sync & Backup

Your collections, profiles, and saved covers all live in one data folder. This page covers three things you can do with them from **Settings → Database**: move that folder somewhere else, copy everything to another device over Wi-Fi, and roll back to the last automatic copy if a sync goes wrong.

## Where your data lives

Everything you add (collections, items, profiles, tracked releases, wishlist, tier lists) sits in a single database file, next to your saved cover images. By default it lives in the app's own folder. You can point the app at a different folder instead, and on desktop you can keep it on another drive.

Open **Settings → Database → Data Location** to see the current folder.

> Keep the data folder out of anything that syncs files in the background (OneDrive, Dropbox, Google Drive, Syncthing). Those tools can grab the database while it's being written and corrupt it. To move data between devices, use Network Sync below, or export instead.

## Moving the data folder

1. Open **Settings → Database → Data Location**.
2. Tap **Change Folder** and pick a folder.
3. What happens next depends on what's in that folder:
   * **Empty folder**: the app asks **Copy Current Data?**. Your collections are copied over and saved covers re-download as needed. There's an optional checkbox, **Copy the image cache too** - turn it on if you want the new folder to work offline right away without re-downloading (it makes the copy larger). The old folder is left untouched.
   * **A folder that already holds a database**: the app offers to **Use It** and switches to that data.
4. The app restarts to apply the change.

**Reset to Default** switches back to the built-in folder. Your custom folder is left exactly as it was, nothing is deleted.

On **Android** the system asks for the "All files access" permission the first time. Find Tonkatsu Box in the list that opens, turn the permission on, come back, and pick the folder again.

If the folder you pick holds a database from a newer version of the app, or a half-copied one, the app tells you and refuses to switch until it's sorted (update the app, or wait for the copy to finish).

## Network Sync (between devices)

Move a full copy of your data from one device to another over the same Wi-Fi. No cloud, no cable, no account. Handy when you set up the app on a new phone, or want a desktop and a phone to match.

1. Open **Settings → Database → Network Sync → Nearby devices** on **both** devices, connected to the same Wi-Fi.
2. Each device shows up under a name (you'll see "This device is visible as ...").
3. On the device that should **receive** the data, tap the other device in the list ("Tap to get its data").
4. The **sending** device shows a request and has to **Allow** it.
5. The data transfers, images follow as a second step, and the receiving device restarts to use it.

Before you confirm, the receiving side offers an **Also transfer settings** checkbox (on by default). It copies the other device's whole configuration - every preference, plus all source keys and logins - so the new device is ready to work right after the restart, no re-entering keys. It's all or nothing; untick it to bring only the data. The checkbox shows up only when the sending device runs a new enough version.

A few things worth knowing:

* This **replaces** all data on the receiving device. A safety copy of the old data is kept right next to the database, so you can roll it back (see Backup below).
* Both devices have to be on the same network. Guest Wi-Fi with "client isolation", or an active VPN, will hide the devices from each other.
* On **Windows**, the firewall may ask for permission the first time. Allow access on private networks.
* If the sending device runs a newer version of the app, update the receiving device first.

Your own uploaded images (collection banners, custom covers, board pictures) travel with the data. Re-downloadable covers are fetched again as needed on the new device.

## Backup: roll back the last sync

Receiving a Network Sync replaces your whole database at once. Just before it does, the app quietly keeps a copy of what you had, right next to the database.

**Settings → Database → Backup** shows when that copy was made, or **No backup yet** if there isn't one. Tap **Restore the previous database** to swap it back. The data you're replacing becomes the new backup, so restoring a second time undoes the first. The app restarts to apply it.

This is a one-step safety net, not a full archive. For a complete, portable copy of everything (collections, tier lists, mood grids, wishlist, settings) in a single file, use **Backup All Data**. See [[Import / Export|Import-Export]].
