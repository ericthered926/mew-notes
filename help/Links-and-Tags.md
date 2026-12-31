---
title: Links and tags · Mew Notes help
permalink: /help/links-and-tags/
---

# Links and tags

- Contents
{:toc .contents}

## Link to another note

1. Type `[[`, or choose **Link to note** in the slash menu.
2. Pick the note from the list.

The link stores the note's permanent id, so it keeps working if you rename the note. Off the line you are editing it shows the note's title. If the note no longer exists it shows "Missing note".

You can also type a note's title: `[[Title]]`, `[[Title#Heading]]` (a heading in that note) or `[[#Heading]]` (a heading in this note). Opening it goes to the heading if you gave one.

- If several notes share the title, Mew asks which one ("Choose a note").
- If none matches, it says "Linked note not found". Right after launch, while Mew rebuilds its search index, this can also happen for a note that exists; try again in a moment.
- If the heading is missing, it opens the note at its top and says "Heading not found".

## Open a link

| Where | How |
|---|---|
| A note opened read-only | Tap or click |
| Touch | Tap, if you are not typing in that text; otherwise a tap places the caret and shows a floating **Open link** pill |
| Mouse | ⌘-click (Mac) or Ctrl-click (desktop), or click the floating **Open link** pill at the caret |
| Keyboard | **Open Link**, ⇧⌘O or Ctrl+Shift+O, for the link at the caret |

On Android, hide the on-screen keyboard first and a tap opens the link directly.

Mew opens `http`, `https` and `mailto` links in your browser or mail app. Any other kind of link is treated as ordinary text.

Opening a linked note adds to a Back history: use the Back button (**on desktop**, Esc also goes back).

## Add a web link block

Choose **Web link** in the slash menu (type `/`, or press the toolbar's **/** button) and enter the address.

- The card fills in the page's title, description, site name and picture (or the site's icon) once the site answers, and keeps them in the note.
- Without a connection, or with **Fetch link previews** off ([Privacy](../privacy.md)), it shows the address.
- To change the address, long-press or right-click the card and choose **Edit Link…**. The new page's preview replaces the old one.
- Pasting an address into text keeps it a link in the text; it never becomes a card.

## Tags

Type `#word` in a note's text. A tag starts with a letter and may contain letters, digits, `-`, `_` and `/` (`#work/plans` is one tag). Tags are not case sensitive. `#` inside code or in a link is not a tag.

To filter by a tag:

- **Tap a tag** in a note to show the notes with that tag. While you are typing in that text, or with a mouse, open it like a link: ⌘-click, Ctrl-click or **Open Link**.
- **Type `#tag` in the search bar.** Finished tags must all match. While you type, Mew suggests up to five tags.
- **Tag sidebar:** choose a tag to show only it. To add or remove it from the filter, ⌘-click it on the Mac; on Android and desktop use the button at the end of its row, or Ctrl-click. Choose **All Notes** to clear the tags.
- **Chips:** on phones, iPad and in narrower windows, tap a chip to turn a tag or filter on or off.

## Tag several notes at once

Select notes in the list and choose **Tags…** (on Android and desktop it is under **⋮**), or choose **Tags…** in one note's menu. Each tag shows whether all, some or none of the notes have it, and you can type a new one. **Apply** writes the notes and offers **Undo**. Adding a tag does not change the note's text. Removing one also takes `#tag` out of the text; you choose whether to delete the word or keep it without its `#`.

## Archive

**Archive** takes a note out of the list without deleting it. It is in a note's menu, its ⋯ menu, the swipe choices and, with several notes selected, the selection actions. The **Archive** view (sidebar or chip) holds archived notes, and lists snoozed notes under **Snoozed** with when they return. Search still finds archived notes and marks them **Archived**. Snoozing an archived note brings it back to the list; editing it does not.

## Hide a note from Siri and Shortcuts

**Hide from Siri and Shortcuts** in a note's ⋯ menu (iPhone, iPad and Mac) keeps the note from everything outside Mew: Siri and Shortcuts cannot list, name, read or change it. Inside Mew it works like any other note. The choice syncs. It does not lock or encrypt the note: for that, see [Encryption and locked notes](Encryption.md).

## Sorting and built-in entries

Tags are sorted by how many notes use them. There are also entries for **Pinned**, **Reminders** and **Archive**, and **Hidden** while a tag is hidden.

- **On iPad** the sidebar shows the tags as chips under All Notes, Pinned, Reminders and Archive.
- **On Mac** the sidebar always shows the tags.
- **On Android and desktop** the sidebar shows in windows 1200 dp and wider; narrower ones show the chips.

See also [Search](Search.md).
