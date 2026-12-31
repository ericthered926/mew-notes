---
title: Reminders · Mew Notes help
permalink: /help/reminders/
---

# Reminders

- Contents
{:toc .contents}

A reminder sits on a line of text in a note. The line is what the reminder is for.

## Add a reminder to a line

1. Put the caret on the line.
2. Type `/remind`, press the toolbar's reminder button, or press ⇧⌘R (Apple) or Ctrl+Shift+R (desktop).
3. Fill in the panel:
   - **What**: the line's text. Editing it edits the line. On an empty line, Mew makes a task.
   - **Time**, **Place** or both: switch on what you want; at least one is needed.
   - **Important**: breaks through where the platform allows.
   - **Notes**: extra text. Its first two lines show in the notification.
4. Read the line under **Place**: it says when Mew will remind you, or what is still missing.
5. Press **Save**. Closing the panel with changes asks first.

Tap a reminder in the note for its menu: mark it **Done**, snooze it, **Edit…** opens the panel again, and **Remove** deletes it. Undo brings a removed reminder back while the note is open.

Each reminder shows as a small chip where you typed it: an icon (a clock, a repeat arrow, a pin for a place, or a snooze moon) and when or where, such as **Today 9:00**, **Arrive · Home**, or both as **Tomorrow 9:00 · Work**. Its colour says where it stands:

- the accent colour: upcoming (outlined when it is due later today)
- the warning colour (amber in the standard theme), starting with **Late**: overdue
- grey: snoozed (it then shows when it comes back)
- grey and struck through: done

Small marks show that it is Important, has notes or has an early alert; **Edit…** shows them.

![A to-do list on an iPhone: two tasks carry reminder chips, one for Friday and one for Monday](images/reminders-iphone.webp)

## A time and a place together

With both on, whichever comes first reminds you, once; marking it done ends both. When it repeats, the place counts on the day it is due.

## Time reminders

- Quick options such as **Later today**, **This evening** or **Tomorrow morning** fill in the time; **Save** keeps it.
- The date and the time each open the system's picker.
- **Time zone**: **Local wherever I am** follows the device, or fix it to a zone.
- **Repeat**: never, every day, every weekday, every week, every month, every year or **Custom**. **Ends** sets when it stops: **Never**, **On date** or **After** a number of times. **End repeat** stops a repeating one.
- **Early alert**: 5 min, 15 min, 30 min, 1 hour or 1 day before.

Ticking the checkbox of a line with a repeating reminder records it as done and moves to the next occurrence.

## Place reminders

Switch on **Place**, then pick **Current location** (not on desktop) or one of your saved or recent places, or **Search for a place** (which also lists them all). Going back returns to the reminder unchanged.

The reminder then shows the place with a small map and its radius:

- **Change** picks another place.
- Choose **When I arrive** or **When I leave**, and set the radius with the slider (100 m to 2 km, or 330 ft to 1.2 mi).
- Switch on **Save to my places** to reuse it.

**Save** keeps the reminder; there is no separate step for the place.

- Place reminders can be a few minutes late.
- **On desktop**, you can set them but they never alert there; a phone or Mac that syncs the note does.
- **On the Mac**, turn on **Place reminders on this Mac** in **Settings › Reminders**; a Mac knows its location only roughly.

Manage **Saved places** in **Settings › Reminders**: Add or tap one to rename, move or resize it on the same place screen. **Distance units** there (Automatic, Feet or Metres) sets how distances read.

## Remind or snooze a whole note

Both are in a note's menu (list row or ⋯):

- **Remind me…** alerts you about the note, at a time, at a place or both, and leaves it in the list. **Remove note reminder** takes it off again.
- **Snooze** hides the note from the list until the time you choose, then alerts you. **Unsnooze** brings it back early.

To keep snoozed notes in the list, turn off **Hide snoozed notes** in **Settings › Reminders**.

A note that has a reminder shows its chip in the notes list.

## The Reminders view

**Reminders** is in the tag sidebar and the chip row, next to **Pinned**. It lists every reminder in one list under date headers: **Overdue**, **Today**, **Tomorrow**, **This week**, **Later** and **Places**. A header with nothing under it is left out, and a note reminder sits under the header for its time. Each row shows the reminder's line, its chip and the note it is in. Tap a row to open the note at that line. Notes snoozed from their menu show here too.

To mark a reminder **Done** or **Snooze** it:

- **Android**: use the row's buttons, or swipe right for Done and left for Snooze.
- **iPhone and iPad**: swipe the same way, or long-press the row.
- **Mac**: right-click the row.
- **Desktop**: use the row's buttons.

Place reminders can only be marked Done.

Done reminders are folded away. **Show done** (with how many) lists them below; **Hide done** folds them again. It folds again each time you open the view.

### Add a reminder from the list

While the Reminders view shows, the add button is **New reminder** (on Android and desktop the round button or the one at the top of the side rail; on Apple the button that otherwise makes a new note). It opens the reminder sheet with an empty **What**: type what it is for, choose a time, a place or both, and press **Save**.

The reminder is written as a task into your **Inbox** note, which Mew makes the first time and finds again afterwards, even if you rename it. If you trash it, the next one makes a new Inbox. A notice reads **Added to Inbox** with **Open** to go to the note.

## When a reminder alerts

The notification offers **Done**, **Snooze 10 minutes**, **Snooze 1 hour**, **Snooze until tomorrow 9:00** and **Open**. An early alert offers only **Done** and **Open**. On Android, tap **Snooze…** to see the three choices, and tap the notification itself to open the note.

Reminders are in the note's text, so they sync with it, and Done or Snooze on one device reaches the others at the next sync.

A reminder that does not repeat stays under **Overdue** until you mark it done, however old it is.

**On desktop**, reminders alert only while Mew is running:

- Turn on **Keep running when the window closes** in **Settings › Appearance** and closing only hides the window. Open Mew again to bring it back; **File › Quit** ends it.
- **Linux** shows a desktop notification, with Done and Snooze buttons where the desktop supports them.
- **Windows** shows a tray notice without buttons. Use the **Reminders** view to mark it Done or snooze it.

Travel and clock changes have limits:

- A reminder can alert a second time after you fly west or set the clock back.
- **On iPhone, iPad and Mac**, if you remove an alert with **Clear All** and then fly east, it can show once more as missed.
- **On iPhone, iPad and Mac**, if the time zone moves past a reminder's time and back again while Mew stays closed, that alert may never come.
- A reminder marked **Done** before its time and then unticked does not alert afterwards if the device was off at that time.

## Settings and permissions

**Settings › Reminders** shows whether this device can alert and where to fix it.

- **Alert on this device**: **All reminders**, **Time only** or **None**.
- **Show note text in notifications**.
- **Hide snoozed notes**: whether a snoozed note leaves the notes list.

| Platform | Needed for alerts |
|---|---|
| iPhone, iPad, Mac | Notifications; location **Always** for places |
| Android | Notifications; **Exact alarms**; **Battery optimisation** turned off for Mew; location **Allow all the time** (with precise location) for places |
| Desktop | Mew running |

On Android without **Exact alarms**, a reminder may alert up to an hour late; the reminder sheet and the top of the Reminders view say so and offer **Allow**.

**On Android**, saving a place reminder asks for precise location, then explains why places need **Allow all the time** before Android asks for it. **Not now** asks nothing; the place panel keeps saying the reminder needs it.

**On Android and desktop**, **Settings › Reminders › Map and search servers** lets you change the map style address and the Photon place search server; **Use OpenFreeMap and Photon** restores the defaults. Addresses must be `https://`.

What the map and search send is in [Privacy](../privacy.md).
