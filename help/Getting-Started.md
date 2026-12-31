---
title: Getting started · Mew Notes help
permalink: /help/getting-started/
---

# Getting started

- Contents
{:toc .contents}

## Make your first note

1. Press the **New note** button.
   - On Android and desktop it is the **+** button. On first launch, the welcome screens offer to set up sync; choose **Skip for now** to do it later.
   - On iPhone it is the pencil-and-paper button at the bottom of the notes list; on iPad and Mac it is in the bar above the list.
   - On a keyboard, use ⌘N (Apple) or Ctrl+N.
   - On Android you can also add Mew's **New note** tile to Quick Settings. On a locked phone it asks you to unlock first.
2. Start writing: the cursor is already in the note.
3. Type a title in the bar at the top. Return moves back into the note.

To start in the title instead, set **Settings › Appearance › New notes start in** to **Title**.

An empty note shows "Start writing, or type / for commands". Mew saves as you go.

Every note you make goes into one flat list. There are no folders; you organise notes with [tags](Links-and-Tags.md) and pins.

![The notes list on an iPhone: a search field, tags, and six notes with their first lines](images/notes-list-iphone.webp)

## New Note from outside the app

On iPhone, iPad and Mac, a widget and a control open Mew on a new note. Neither shows anything from your notes.

- **Widget:** add Mew's **New Note** widget to the home screen or lock screen, or on a Mac to the desktop or Notification Center.
- **Control:** add **New Note** to Control Center or the lock screen, or assign it to the Action button. On a Mac this needs macOS 26 or newer.

A locked iPhone or iPad asks you to unlock it first.

## Text and Draw modes

The mode switcher in the editor has two choices:

| Mode | What it is for | Apple | Elsewhere |
|---|---|---|---|
| **Text** | Writing. Markdown is styled as you type. | ⌘1 | Ctrl+1 |
| **Draw** | Pens, highlighter, eraser and lasso. | ⌘2 | Ctrl+2 |

The shortcuts work on the Mac, the desktop, and an iPad or Android device with a keyboard. If you never draw, turn off **Settings › Drawing › Drawing mode** (on the Mac, **Settings › General**) to hide the switcher.

Markdown markers are hidden away from the line you are editing (turn that off in the ⋯ menu). A note saved by a newer
version of Mew opens read-only until you update.

## Pin, rename, select, delete

- Right-click (Mac, desktop) or long-press (iPhone, iPad) a note for its menu: **Pin**, **Archive**, **Remind me…**, **Rename**, **Export**, **Delete** and more. On Android a long press selects the note instead; with one note selected, **More** (⋮) in the bar opens its menu. Pinned notes stay at the top.
- To act on several notes, choose **Select**. On the Mac you can also ⌘-click or ⇧-click them.
- **On iPhone, iPad, Mac** (with a trackpad) and **Android** you can also swipe a row. Swipe right pins and swipe left deletes unless you change it in [Settings](Settings.md).
- A deleted note goes to the Trash, and a notice offers **Undo**.

## A note in its own window

On desktop, Mac and iPad, **Open in New Window** in a note's menu puts it in a window of its own, so you can write in it beside the list or another note. On desktop and Mac it is also in the **File** menu.

On the Linux and Windows desktop:

- Choosing a note that already has a window brings that window to the front. Links in it open in the main window.
- Closing a note's window saves the note.
- Closing the main window closes the note windows too, unless **Keep running when the window closes** is on.
- Note windows that were open when you quit open again at the next start, where they were.

## Filter and sort the list

- **Filter**: Any Time, Last 24h, Last 7 days or Last 30 days.
- **Sort**: Recently modified, Recently created or Title (A–Z).

Both are in the list's bar on Android and desktop, under **View options** in the bar on iPhone and iPad, and in the **View** menu on the Mac.

On every platform, **Pinned**, **Reminders** and **Archive** are in the tag sidebar or the chip row. The sidebar also has **All Notes**.

## Where your notes are stored

Each note is one `.mew` file; large attachments are kept in a hidden `.mew-assets` folder beside the notes. By default
they are in:

| Platform | Folder |
|---|---|
| Mac app | `~/Library/Containers/com.mew-kmp.app/Data/Documents/MewNotes` |
| iPhone and iPad | The app's private storage |
| Android | The app's private storage |
| Linux | `~/.local/share/mew` (or `$XDG_DATA_HOME/mew`) |
| Windows | `%APPDATA%\mew` |

To move notes on the desktop, use **Settings › Sync & Storage › Storage location**. On the Mac, use **Settings › General › Notes Location › Choose Folder…**; **Show in Finder** there opens the current folder.

Do not put the notes folder inside a cloud-synced folder. Use a [mirror folder](Sync.md) instead, and never point two running copies of Mew at the same folder.
