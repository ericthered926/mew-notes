---
title: Backup, export and import · Mew Notes help
permalink: /help/backup-export-import/
---

# Backup, export and import

- Contents
{:toc .contents}

## Export one note

Open the note's ⋯ menu and choose **Export…** (**Export** on Apple), or use the note's row menu. Formats:

| Format | Good for |
|---|---|
| **Markdown (.md)** | Reading elsewhere; drops what Markdown cannot hold |
| **Mew archive (.mew)** | Keeping everything, for another Mew: the one file holds the note and all its attachments |
| **PDF (.pdf)** | Printing and sharing; looks like the note in the Light theme, with links you can click; pictures other than JPEG become labels, drawings stay sharp; every script your device has fonts for prints, Arabic and Hebrew from right to left; emoji print in colour as your device draws them |

Also in the menu:

- **Copy as Markdown**.
- **Share…** sends the note as Markdown through the system share sheet, without its attachments (Android, iPhone,
  iPad, Mac; not desktop).

Choose **Select** to pick several notes and export them as a `.zip`.

To move a note to another Mew with everything in it, export it as a Mew archive. Copying a note's file out of the
notes folder by hand takes only its small attachments; the large ones are kept beside it, and another Mew shows them
as **Attachment not found**. A note with an attachment that is not on this device (still downloading, say) cannot be
exported as `.mew`; Mew says so. A single Markdown file carries no attachments, and Markdown and PDF exports leave
out files over 64 MB.

## Back up the whole vault

1. Open **Settings › Sync & Storage** (Mac: **General › Backup**).
2. Choose **Export & backup…** and pick a format:
   - **Mew backup (.zip)**: every note with its attachments. Use this for backups.
   - **Markdown bundle** or **PDF bundle**: a file for each note, written into a folder you pick.
3. Choose where to save it.

On Android, saving over an earlier export leaves it alone until the new one is finished. If the finished one cannot be
written there, the chosen file may be incomplete: Mew says so and keeps the finished export, with **Save again**, until
you save it, delete it or another export is saved. Some online storage does not let Mew check what it wrote: Mew says
that too, and keeps the export the same way.

A Mew backup does not hold the Trash, your settings, or an attachment that has not finished downloading to this device.

With [encryption](Encryption.md) on, a Mew backup is encrypted too: keep the passphrase or recovery code that goes with it.
Markdown and PDF bundles are readable.

Sync is not a backup: a deletion syncs too. Keep a `.zip` somewhere safe.

Uninstalling Mew from a phone or tablet deletes its notes there: any that are neither synced nor exported are gone. On Android, Google's app backup does not include them. On a computer the notes folder stays.

## Restore or import

Use **Restore from backup…** in the same place. It accepts:

- a Mew `.zip` backup
- a `.zip` of Markdown files in folders, with their images: a Markdown bundle, or a vault from another app such as
  Obsidian. Zip the folder first
- a `.mew` file
- a `.md` or `.txt` file

Notes go into your current notes:

- **From a Mew backup or a `.mew` file**, a note you still have is merged with the backup's copy, not duplicated. That
  does not undo your changes: what you wrote since the backup stays.
- **From Markdown or text**, every file becomes a new note. Importing the same files twice gives you two of each.
- If the copy of a note on your device is damaged, the backup's copy is added beside it.
- If the backup file itself is damaged, Mew says so and restores nothing.

Mew skips a `.mew` file from a newer version, one that cannot be read, and a text file that is not UTF-8. Afterwards it
counts what did not come in, including files no note links to, and names the first few. **Settings › About › Logs**
lists them, up to 500; those file names are then in the log if you share it.

In Markdown files:

- A `# Title` on the first line, or first below a `---` front matter block, becomes the note's title when an empty line
  follows it. Otherwise the file's name does.
- Pictures and files the note links to (`![](Attachments/pic.png)`, `![[pic.png]]`) come along with it. A link alone on
  its line becomes the picture or file; inside other text it stays as text and the file is added below that paragraph.
- A web address, or a link that matches nothing, stays the text you typed.
- Links written with a note's title (`[[Title]]`, `[[Title#heading|alias]]`, `![[Title]]`) are linked to that note. If
  more than one note has the title, the link stays as typed.
- A drawing from Mew's own Markdown export comes back as an SVG file, which Mew keeps but cannot show: tap it to open it
  in another app.

## Send things into Mew

- **On iPhone, iPad and Mac**, use the share sheet and choose Mew to make a note from text, links, pictures, videos or files. On these, you can also drop text and Markdown files on the notes list.
- **On Android**, share text or files of any type to Mew. A shared web page keeps its title. A shared backup `.zip` is restored only after you confirm.
- **Open with Mew** (all platforms): a `.mew` or Markdown file opened from a file manager, Files or Finder becomes a note made from a copy. The file itself is not changed.
  - On Linux and Windows, double-click a `.mew` file; for a Markdown file choose Mew under Open With.
  - Android has no file type for `.mew`, so Mew can be offered for other files too; it says it cannot open them.
- A shared or opened `.mew` never changes a note you have. If you have the same note with the same content, that note opens; otherwise it becomes a separate note. Restoring a backup merges instead (above).
- Each other shared file becomes a note named after it. Files up to 1 GB are attached.
- If something cannot be saved as a note yet (the device is full, or a `.mew` from a newer Mew), Mew keeps it, says so and tries again later. A damaged `.mew` becomes a note with the file attached, which says Mew could not open it. If Android cannot even copy what you shared, Mew says it does not have it, so you can share it again.

## Change where notes live

See [Getting started](Getting-Started.md).
