---
title: Troubleshooting · Mew Notes help
permalink: /help/troubleshooting/
---

# Troubleshooting

- Contents
{:toc .contents}

## Sync

**Sync says Offline or Sync failed.** Settings › Sync & Storage (the Mac's Sync tab) shows the message (on the Mac, so does clicking the sync button in the note window's toolbar). After a connection problem Mew tries again on its own. If it keeps failing, check **Settings › Sync & Storage › Server connection › Test connection**.

**Sync does nothing and shows no error.** If the system keychain or keyring is locked, Mew waits and tries again once it can read your login. Unlock the keyring. If saving a login fails you see "Couldn't save the login to the system keychain. Unlock it and try again."

**"Insecure http:// URL rejected".** Use `https://`, or, for a server on your local network, turn on **Allow http on your local network** (see [Sync](Sync.md)).

**"http:// is only allowed for a server on your local network".** The server's address is not on your own network, so Mew needs `https://` for it. If the server is at home, use its local address (`192.168.…`, `nas.local`) instead of a public name.

**Nothing syncs on mobile data.** **Automatic sync on Wi-Fi only** may be on; **Sync now** always runs.

**"Mew can't reach this folder anymore".** Its permission was removed or its drive is not connected. Reconnect it, or choose the folder again in **Settings › Sync & Storage**.

**A note needs a newer Mew** ("1 note needs a newer Mew to sync"): a newer version of Mew wrote the note. This version leaves it as it is. Update Mew on this device.

## Notes

**"Saved by a newer version of Mew."** Mew shows the note read-only, or not at all if it cannot read it. Update Mew.

**"This note couldn't be read".** The file is damaged, and Mew does not change it. **Recover Text** often gets its text back as a new note "(title) (recovered)":

- **Android and desktop**: in the notice that appears when the note will not open, or in the note's menu in the list.
- **iPhone, iPad and Mac**: on the note's "Couldn't open this note" page.

Drawings and attachments are not recovered this way; restore the note from a [backup](Backup-Export-Import.md) for those.

**Recovery Copies…** in a note's ⋯ menu. Before sync merges another device's changes into a note, it keeps the note as it was, for 30 days (the newest three per note). If a merge went wrong, open **Recovery Copies…** and choose **Restore as New Note**: the copy becomes a new note "(title) (recovered date time)" beside it, and the note itself is not changed. The entry shows only when the note has copies.

**I copied a note's file in a file manager.** The copy becomes a separate note by itself, a few minutes after the
copying is done and while Mew is open or syncing. Links and the note's own reminder stay with the original; a reminder
written in the text is in both notes, so both alert. Copy notes in Mew's own notes folder: a copy made on the server or
in the synced folder can stay tied to its original, so that a link opens only one of the two.

**"(recovered)" in a title.** The note was moved or deleted elsewhere while you had unsaved changes; they were kept as a new note. Recover Text and Recovery Copies… name their new notes the same way.

**"(conflict)" in a title.** An edit that could not be merged into a renamed note was kept as its own note. See [Sync](Sync.md).

**"Downloading…" on a picture, video or file.** The note arrived and its attachment is still on its way. It shows
as soon as it lands; check that sync is running (**Settings › Sync & Storage**, on the Mac the **Sync** tab, which
also says how many attachments are not on this device yet). On a metered connection it waits if **Automatic sync on
Wi-Fi only** is on; **Sync now** always runs. If it never changes, the copy on the server or in the shared folder may
be damaged or refused; Mew tries it again once a day.

**"Attachment not found".** If sync is off on this device, turn it on. Otherwise no device has sent this attachment
to the server or shared folder yet: open Mew, with sync on, on the device that added it. A large file still being
written into a shared folder can show this for a while; a later sync picks it up. It also shows when the note's file
was copied out of the notes folder by hand, which leaves large attachments behind: export the note as a Mew archive
to move it.

**"Mew can't open its storage".** Mew could not open the place it keeps your notes or settings, so it shows this instead of an empty list. Nothing was deleted. The reason line says what failed: free some space, or restart the device, then choose **Try again**.

**"Sync couldn't start".** Sync could not be set up when Mew started; the reason follows. Check **Settings › Sync & Storage**, then restart Mew.

**I deleted a note.** Use **Undo** in the notice, or open the **Trash**: **Settings › Trash** on Android, desktop, iPhone and iPad, or the Mac's **Settings › Trash** tab. Tap a note to read it first. **Restore** brings a note back; **Delete Permanently** cannot be undone. Notes stay in the Trash until you empty it.

## Encryption

**I forgot my passphrase.** On a device that is set up, open **Settings › Sync & Storage › Encryption** (the Mac's
**Sync** tab) and choose **Change passphrase…**: your face, fingerprint or device passcode is enough there. On Linux and
Windows, and on a new device, you need the recovery code: choose **Use recovery code**. Without a device that is
set up, the passphrase or the code, the notes cannot be opened by anyone.

**"Can't reach this device's key".** Unlock the device or its keyring. If it stays, enter your passphrase.

**"Encryption is waiting".** The file of your key is missing or damaged on your server or in your shared folder.
Sync a device that is already set
up: it puts the file back.

**"Update Mew on this device".** A newer version encrypted the notes. Update Mew here.

## Reminders

**A reminder did not alert.** Open **Settings › Reminders** and look at **Can reminders alert here?**. Check **Alert on this device**. On Android, allow exact alarms and turn off battery optimisation. On desktop, Mew must be running.

**Place reminders do not alert.** They need location **Always** (Apple), or **Allow all the time** with precise location (Android). On the Mac, also turn on **Place reminders on this Mac** in **Settings › Reminders**. They never alert on desktop.

## Video or a phone's recording does not play on desktop

Install [VLC](https://www.videolan.org/vlc/), then quit Mew and open it again.

## Find the logs

**Settings › About › Logs** shows the log, newest first, including earlier runs. To report a problem, write to
[contact@no-time.us](mailto:contact@no-time.us), say what happened and on which device, and attach the log:

- **Android, iPhone, iPad and Mac**: **Share logs** makes one text file, `mew-logs.txt`, for the share sheet.
- **Desktop**: **Save logs…** saves that file where you choose.
- **Copy all** (Android and desktop) copies the same text.

Logs can include note titles, never note text or passwords. Nothing is sent unless you share it. **Clear** empties the log.

If Mew does not start on desktop, the log files are in `~/.local/state/mew/logs` (Linux) or `%LOCALAPPDATA%\mew\logs`
(Windows).

**On desktop**, "Mew is already open. Switch to its window." means another copy is running.
