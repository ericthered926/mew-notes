---
title: Writing and Markdown · Mew Notes help
permalink: /help/writing-and-markdown/
---

# Writing and Markdown

- Contents
{:toc .contents}

Mew keeps your text as plain Markdown and styles it as you type. On the line you are editing, the markers (like `**`) show; on every other line they are hidden.

## Show or hide the markers

- **Hide Markdown syntax** turns marker hiding on or off. It is on by default, in **Settings › Appearance** and in the note's ⋯ menu. On Mac and iPad it is also in the **View** menu.
- **Easy mode** (**Settings › Appearance**, or the ⋯ menu) never shows the markers and offers only the basic formats. While it is on, **Hide Markdown syntax** and **All Formats & Shortcuts…** are not offered.

![A recipe on an iPhone: headings, a bulleted and a numbered list, a highlight and a quote](images/writing-iphone.webp)

## Supported Markdown

| You type | You get |
|---|---|
| `**text**` | Bold |
| `*text*` | Italic |
| `++text++` | Underline |
| `~~text~~` | Strikethrough |
| `==text==` | Highlight |
| `` `code` `` | Inline code |
| `^text^` and `~text~` | Superscript and subscript |
| `[text](url)` | Link |
| `# ` to `###### ` | Headings, six levels |
| `> ` | Quote |
| `- ` and `1. ` | Bulleted and numbered lists |
| `- [ ] ` | Checklist |
| Three backticks on the lines above and below | Code block |
| `---` on its own line | Divider |
| `::: note` to `:::` | Callout (types: note, info, tip, warning, danger) |
| `[^1]` | Footnote. Tap it to go to its text, and tap the text's `[^1]:` to come back |
| `:   ` under a term | Definition |
| `*[ABBR]: meaning` | Abbreviation. Tap the word to see its meaning |
| `$x$` and `$$` | Math, styled as text; formulas are not rendered |
| `[[` | Link to another note, see [Links and tags](Links-and-Tags.md) |
| `#tag` | Tag |
| `[[Note#Heading]]` | Link to a heading in another note |
| `![[Note]]` | Link to a note (nothing is embedded), shown as `↳ Title` |
| `%%text%%` | Comment, see below |
| `> [!tip] Title` | Callout with its own title, shown bold. It can fold, see below |
| `---` lines with `tags: [a, b]` at the very start | Front matter, see below |

To show a note link under another name, add the name after a bar: `[[Note|alias]]`.

With a mouse, ⌘-click (Mac) or Ctrl-click (desktop) a footnote or an abbreviation instead of tapping it.

For the full searchable list with shortcuts, choose **All Formats & Shortcuts…** at the end of the **Aa** list, or in the **Format** menu (⌘/ or Ctrl+/).

**Comments**

- Away from the caret a comment leaves only a small mark (a dashed line for a block). It is not printed in a PDF or read aloud; a Markdown export keeps it.
- It can span lines of one paragraph, or stand between two `%%` lines.
- Nothing inside it counts: no tags, links or reminders.

**Folding callouts**

- Put `-` (folded) or `+` (open) right after the `]`: `> [!tip]- Title`.
- Tap a folded title to unfold it, or the ▸/▾ to fold and unfold. Folding changes only what you see, not the note.
- On Apple devices VoiceOver also offers **Fold** and **Unfold**.

**Front matter**

- Its tags count as the note's tags. Away from the caret it shows as one **Properties** line on a card.
- Write its tags without `#`, or in quotes (`'#b'`).

## Formatting without typing Markdown

- The **Aa** button opens the format list.
- The toolbar shows the formats you use most. You choose which ones, see [Settings](Settings.md).
- Keyboard shortcuts are in [Keyboard shortcuts](Keyboard-Shortcuts.md).
- **On Android**, select text: the selection menu lists bold, italic, link and the other inline formats after the system's own items (under **⋮** if they do not fit).
- **On iPhone, iPad and Mac**, select text and use the **Format** submenu of the edit menu or right-click menu.

## The slash menu

Type `/` at the start of a line or after a space, or press the toolbar's **/** button. Keep typing to narrow the list, then choose with the arrow keys and Enter or Tab. It offers:

- Headings, quote and lists.
- Things to insert: **Divider**, **Table**, **Drawing**, **Image**, **Voice note**, **Video**, **File**, **Web link**, **Map**, **Link to note** and **Reminder…**. With a camera, **Take Photo** (iPhone, iPad, Android) and **Scan Document** (iPhone, iPad).
- The advanced formats (code block, callout, math and more) and the inline styles (bold, italic, highlight, link and more).
- Commands: **Draw mode**, **Find in Note** (Apple) and **Formats & Shortcuts**.

Turn it off with **Slash commands** in **Settings › Appearance**; the **/** button goes too.

## Checklists

Start a line with `- [ ] ` or use the **Checklist** button. Tap the box to tick it. **Toggle Task** (⇧⌘U or Ctrl+Shift+U) ticks the line the caret is on. Press Return on a list line to continue the list. Use Tab and Shift+Tab to indent and outdent on a hardware keyboard.

Three actions work on one list, an unbroken run of list lines. Right-click or long-press one of its boxes, or type `/` on the list:

- **Move Done to Bottom**: open items first, then done ones, each group in the order it had.
- **Untick All**: for a list you use again. A reminder that has already passed does not ring again.
- **Delete Done**: removes the done items. The notice offers **Undo**.

The note's **⋯** menu has the same three for every list in the note, each list by itself. How they treat the items:

- Nested items move with their parent. A ticked parent with open items under it stays.
- Plain bullets and numbered items keep their place, and tasks never cross them.
- A repeating task never counts as done.
- A list ends at a blank line followed by text that is not a list item.

With **Move ticked items to the bottom** on (**Settings › Appearance**, off by default), an item you tick in the editor moves below its list's open items after a moment, so a slip can be unticked in place. It waits while text is selected. An item ticked from a notification stays where it is.

## Tables

Insert a table with `/table`.

- Tab and Shift+Tab move between cells. Enter moves down. Tab in the last cell adds a row.
- Each row and column has a menu to insert, move or delete it. The column's menu also aligns it.
- **Convert Table** in the slash menu turns a Markdown pipe table under the caret into a Mew table.
- Text in cells is searchable, but hashtags in cells are not counted as tags.
- On-screen keyboards have no Tab key; use the **+** buttons at the table's edges to add a row or column.

## Move, duplicate and delete blocks

Pictures, tables, drawings and other blocks have a menu: long-press or right-click. It offers **Copy**, **Copy text** (a drawing with recognised handwriting), **Duplicate** (not for drawings), **Move up**, **Move down**, **Download**, **Share…** (not on desktop) and **Delete block**, each where it applies. Pictures and videos also have **View full screen**. On Android and desktop the menu resizes too: **Wider** and **Narrower** for pictures and videos, **Taller** and **Shorter** for drawings. On a keyboard, with a block selected, see [Keyboard shortcuts](Keyboard-Shortcuts.md).

Backspace at the start of text right under a block selects the block; press it again to delete it. Some Android soft keyboards do not send this key; use the block menu there.

## Undo and redo

Undo and redo are in the editor's bar. After a deleted note, **Undo** is in the notice (and ⌘Z on the Mac).

## Platform notes

- **Text size:** pinch the note on Android, iPhone and iPad, or on the Mac's trackpad. On Mac and iPad **View › Bigger / Smaller / Actual Size** does the same; **on desktop** those commands zoom the whole window.
- **Find in the open note:** choose **Find in Note** from the note's ⋯ menu, or press ⌘F / Ctrl+F. On Android and desktop a bar opens under the title and counts the matches: Enter goes to the next one, Shift+Enter to the previous one, and Esc closes it. On Mac the Edit menu's Find works too.
- **Replace in the open note:** on Android and desktop, press the find bar's pencil button or Ctrl+H; on Mac, iPhone and iPad use the system find bar's Replace. **Replace** changes the current match and goes to the next; **Replace All** changes every one in one Undo step and says how many.
- **What Replace leaves alone:** a match whose change would alter a note link, a reminder or a picture, and in Easy mode anything hidden. Mew says how many it left and why.
- **Link words:** select them and paste a web or mail address over them, or choose **Link** (⌘K / Ctrl+K): a small dialog asks for the text and the address (`http`, `https` or `mailto`). With the caret in a link, it edits that link.
