---
title: Encryption and locked notes · Mew Notes help
permalink: /help/encryption/
---

# Encryption and locked notes

- Contents
{:toc .contents}

Encryption is off until you turn it on. With it on, everything Mew writes into the notes folder, to your sync server or
shared folder and into backups is encrypted, titles and file names included. In Mew your notes open as before, without
asking. You can also [lock single notes](#lock-a-note), so that they ask first.

> **If you lose your passphrase, your recovery code and every device that is set up, all your notes are lost.** Nobody
> can recover them for you: there is no account and no Mew server.

## Turn it on

1. **Update Mew on all your devices.** An older version cannot open encrypted notes.
2. If you use sync, check that it works. Mew syncs everything once before it starts.
3. Open **Encryption** in **Settings › Sync & Storage** (the Mac's **Sync** tab) and turn on **Encrypt my notes**.
4. Choose a passphrase of at least 10 characters. Several words work well.
5. Save, print or write down the **recovery code**, and keep it somewhere other than this device.

Mew then encrypts your notes in the background, and goes on after you quit and reopen it. You can keep writing
meanwhile. Until it is done, the rest are still readable in the notes folder and on your server.

## Your other devices

Each of your other devices says that your notes are encrypted and asks for the passphrase, once. Until you enter it,
new notes you write there stay on that device. The recovery code works too.

## Passphrase, recovery code and key

These are on the **Encryption** page. Mew asks that it is you before it changes anything.

| You want to | Choose |
|---|---|
| Use another passphrase | **Change passphrase…** |
| Get a new code; the old one stops working | **New recovery code…** |
| Shut out a lost device, or someone who learned your passphrase | **Replace the key…** |

Changing the passphrase is not enough if someone learned the old one: with an old copy of your files, the old one still
opens them. **Replace the key…** encrypts every note again, with a new passphrase and a new recovery code. Copies and
backups someone already has still open with the old ones.

If you use sync, your server must be reachable for any of these.

## Lock a note

With encryption on, choose **Lock Note** in a note's menu. Until you unlock it, only its title and tags show, also in
the list, in search and in reminders. A note you lock on one device is locked on all of them.

- **To open it**, use Face ID, Touch ID, your fingerprint or the device's passcode, or your passphrase. The desktop app
  for Linux and Windows asks for the passphrase or the recovery code.
- **Unlocking opens every locked note.** They lock again when you lock another note, when you choose **Lock now**, when
  the screen locks (not on Windows), or once Mew has been in the background (on a computer, once you have been in
  another app) for a minute. **Lock again** on the **Encryption** page changes how long.
- **Exporting, sharing or deleting** a locked note asks first, unless your notes are unlocked. **Remove Lock** asks
  every time.
- Siri and Shortcuts cannot read a locked note's text.

A lock stops someone who picks up your device from reading the note in Mew. Anyone who knows the device's passcode can
open it.

## Backups

A **Mew backup (.zip)** of encrypted notes is encrypted. Restoring it asks for the passphrase or recovery code you had
when you made it, unless this device already has the key. After you replace the key, keep the old code for as long as you
keep the old backups.

Markdown, PDF and `.mew` exports are ordinary readable files.

## What it does not hide

- **From your server**: how many notes and attachments you have, their sizes and when they change. It can also hold back
  a change, send an older version or delete notes, but not read or change what they say.
- **Copies made before**: your server's own backups or history, and anything you exported or shared.
- **On your device**: Mew's search index, small previews and attachments opened in other apps are kept readable in the
  app's own storage, outside the notes folder, and Mew's log can hold note titles. Your device's own lock and disk
  encryption protect those.
- **On a computer without a keyring**: Mew keeps the key in a file and says so. Someone who can copy your files from
  that computer can read your notes.

Files in the notes folder get random names, and other apps cannot read them.

## Turn it off

Turn off **Encrypt my notes** on the **Encryption** page. All notes become readable in the notes folder and on your
server, and locked notes lose their lock. Your other devices stop syncing until you choose there whether to stop
encrypting too.
