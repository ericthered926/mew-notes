---
title: Sync · Mew Notes help
permalink: /help/sync/
---

# Sync

- Contents
{:toc .contents}

Sync is optional. Without it your notes stay on this device ("Local only"). You choose a destination: a **WebDAV server**, or a **Shared folder** that another app (Syncthing, Dropbox, iCloud Drive…) syncs.

Settings are in **Settings › Sync & Storage** on Android, desktop, iPhone and iPad, and in the **Sync** tab of Settings on the Mac. Below, **Sync & Storage** means the Mac's **Sync** tab too.

## Set up a WebDAV server

1. Choose **WebDAV server**.
2. Open **Server connection** (on the Mac the fields are on the tab itself) and enter:
   - **Server URL**
   - **Username** and **Password**
3. Press **Test connection**. "Connected ✓" means it works.
4. Use **Sync now** to run it.

It works with any WebDAV server, such as Nextcloud, ownCloud, Synology, Apache, Copyparty and `rclone serve webdav` (which fronts other storage services). Mew detects the type itself.

## Set up a shared folder

A shared folder is a folder that another app keeps the same on each of your devices: Syncthing, Dropbox, iCloud Drive, Google Drive for desktop, the Nextcloud or OneDrive desktop client. Mew writes your notes into it and reads what your other devices wrote; the sync app only carries the files, and Mew merges the notes itself.

1. In **Settings › Sync & Storage**, choose **Shared folder**.
2. Tap **Folder** (or **Choose…**) and pick the folder in the system's picker.
3. Do the same on each device, picking the same shared folder there. Mew syncs at once, and then [as often as with a server](#how-often-it-syncs).

**Settings › Sync & Storage** shows when it last synced and, after a sync, how many conflict copies it merged back and how many notes are still arriving (being downloaded or written by the sync app; Mew reads them on a later sync).

### Syncthing (Android, desktop)

1. Install Syncthing on each device (on Android, Syncthing-Fork) and share one folder between them, for example `Mew`.
2. On Android, pick that folder in Mew's folder picker (Internal storage › Sync › Mew, or wherever Syncthing keeps it) and allow access. Mew keeps the permission, so it syncs after a restart and in the background.
3. On a computer, pick the same Syncthing folder.

Mew ignores Syncthing's own files and folders, and merges its conflict copies (`Note.sync-conflict-….mew`) back into their notes.

### Dropbox (iPhone, iPad, Mac, desktop)

- **Mac and desktop**: pick a folder inside your Dropbox folder.
- **iPhone and iPad**: Dropbox must be installed and turned on in the Files app (Browse › ⋯ › Edit). Then pick a Dropbox folder in Mew's picker.

Dropbox's "conflicted copy" files are merged back into their notes.

### iCloud Drive (iPhone, iPad, Mac)

Pick a folder in iCloud Drive (for example iCloud Drive › Mew) on each device. A note iCloud has not downloaded yet is asked for and left alone until it is there; it is never taken for a deleted note. iCloud's "Note 2.mew" copies are merged back.

### Good to know

- Keep the notes folder itself out of the shared folder; Mew keeps its own copy and syncs it with the shared folder.
- Don't sync the folder with two-way `rsync`: it cannot tell which side changed. Use a sync app or WebDAV.
- Delete notes in Mew. A note file you remove from the notes folder with a file manager comes back at the next sync; one you move to another folder there moves on every device.
- A note you delete from the shared folder by hand goes to the Trash. If every note vanishes at once, or more than half of ten or more notes, Mew keeps them on this device and asks first.
- Notes that vanish from a WebDAV server without being deleted in Mew also stay on this device until you choose **Keep Them Here** or move them to the Trash.
- A file a sync app is still writing is left alone for a few seconds; a note that is not whole yet is never opened or treated as damaged.
- A note still cut short after an hour was left by an interrupted copy. A device that has the whole note writes it again and keeps the cut-off file beside it (`….damaged-…`).
- If Mew can no longer reach the folder (the permission was removed, the drive unplugged), Settings says so; choose the folder again.
- On Android a cloud drive's app (Google Drive, Dropbox) does not keep a real folder on the phone: use Syncthing, or a WebDAV server (`rclone serve webdav` can front those drives).
- Leave every folder whose name starts with `_mew-` where it is, on the server or in the shared folder.
  `_mew-assets` holds large attachments. With [encryption](Encryption.md) on, `_mew-sealed` holds all your notes and
  `_mew-keys` the key that your passphrase opens.
- Attachments download as part of sync, so **Automatic sync on Wi-Fi only** covers them too.
- An attachment no note uses any more is removed from the server after at least 30 days. Mew checks about once a
  week, so it is usually five to six weeks, and longer if you sync seldom or several devices share the checks.
  Notes in one device's Trash do not keep it on the server; that device still has its own copy, and restoring the
  note puts it back.

## How often it syncs

- **Sync on save**: after each save.
- **Sync in background**: also while Mew is closed, on Android, iPhone and iPad. The system decides when, at most every 15 minutes, and waits when the battery is low or saving power. On a computer Mew syncs only while it is running.
- **Sync interval**: how often Mew syncs on its own, 5 to 120 minutes. It also syncs when you open it.
- **Automatic sync on Wi-Fi only** (WebDAV server; not on Linux and Windows): automatic syncs skip metered connections. **Sync now** always runs. A shared folder needs no network: it syncs offline too.
- **Sync settings**: off until you turn it on, on each device. It syncs theme, fonts, toolbar, shortcuts, swipe actions, drawing tools, the list's sort and hidden tags, and the editor's switches. Saved places and map servers sync with them. Text size, the toolbar's position and hiding Markdown marks stay on each device.

To sync by hand, pull down the notes list on iPhone, iPad and Android, use **File › Sync Now** on the Mac and desktop (⇧⌘S or Ctrl+Shift+S), or tap **Sync now** in **Settings › Sync & Storage** anywhere. Sync & Storage shows the last sync or the current error.

If a sync fails, Mew shows a message; when syncs keep failing on their own it shows once, not on every try. On the Mac, look at the sync button in the note window's toolbar instead: it says Synced, Syncing, changes waiting, Offline or Sync failed. Click it to sync or to see the error.

## When two devices change the same note

Mew merges automatically and never asks. Text edits on both devices are kept, even on the same line in most cases,
and so are new blocks and ink. In a table, changes to different cells, rows and columns are all kept; if both
devices change the same cell, the later change wins. For a thing that has one value, such as a picture's size, the
later change wins too. You may see "Merged changes from another device".

Two special cases leave an extra note:

- **"(conflict)"** in the title: a note was renamed on another device while you had unsynced edits to it here, so your edits stayed as a separate note.
- **"(recovered)"** in the title: a note vanished while you had unsaved edits, and they were kept.

When a cloud service makes its own "conflicted copy", Mew folds it back into the note if it is the same note. With [encryption](Encryption.md) on it cannot: the copy stays in the shared folder, and Mew does not show it.

Deleting a note on one device moves it to the Trash on the others. If another device changed the note in the meantime, the note comes back instead. A note saved by a newer version is never overwritten; see [Troubleshooting](Troubleshooting.md).

## Security

- To keep your notes unreadable on the server or in the shared folder, turn on [Encryption](Encryption.md).
- **Allow http on your local network** lets you use an `http://` address for a server on your own network: an address such as `192.168.1.20`, `10.0.0.5` or `localhost`, a `.local` name, or a one-word name such as `nas`. Your password and notes then cross that network unencrypted. A server anywhere else must use `https://`, with the switch on or off.
- Your login is kept in the system's secure storage: Keychain on Apple, Android Keystore, and the OS keyring on desktop. Passwords never go into plain settings or logs.
- **On desktop without a keyring** (for example a headless Linux), the login is kept in an encrypted file, with its key on the same computer. That is weaker than a keyring; Settings says so.

If sync stops, see [Troubleshooting](Troubleshooting.md).
