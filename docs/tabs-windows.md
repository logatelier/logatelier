# Tabs, groups and windows

Every log, device and console opens in a tab of its own. Tabs that belong together can sit in a
**group**, under a label on the tab row that folds them. A log's or console's tab can move to
a **window of its own**, to see it beside another tab. And **focus mode** shows only the log. Most
tabs come back after a restart.

<p align="center">
<img src="../images/tab-groups.png" alt="Two tab groups, and one search over the three logs of the first: an Android log, a kernel log and a DLT log" width="100%">
</p>

| To | See |
|---|---|
| Keep tabs that belong together in a group | [Keep tabs that belong together](#keep-tabs-that-belong-together) |
| Open, close, or bring back a closed tab | [Opening and closing tabs](#opening-and-closing-tabs) |
| Go to another tab by keyboard | [Moving between tabs](#moving-between-tabs) |
| Filter one file two ways at once | [Two views of one file](#two-views-of-one-file) |
| Group, fold, rename or ungroup tabs | [Tab groups](#tab-groups) |
| Put a tab in a window of its own | [A tab in a window of its own](#a-tab-in-a-window-of-its-own) |
| See only the log | [Focus mode](#focus-mode) |
| Go back to where you were | [Back and Forward](#back-and-forward) |
| Know what comes back after a restart | [After a restart](#after-a-restart) |

---

## Keep tabs that belong together

Say you test a head unit with three tabs open: its Live tab, its serial console, and a log file
from an earlier run to compare with.

1. Right-click the Live tab's title → **Add to new group…**. In the card, type *Run 12* and click
   **Add**. The tab now sits under a *Run 12* label on the tab row. If it was in its device's own
   group, it leaves that group.
2. Drag the console's tab and the earlier log's tab next to the Live tab, inside the group, or
   right-click each → **Add to group** → *Run 12*.
3. To search all three at once, choose **Edit → Search in → This group**: the **Search** page
   (<kbd>Ctrl+Shift+F</kbd>) then lists each tab's lines under its name.
4. To make room on the tab row, click the *Run 12* label: the group folds to its name and how
   many tabs it hides. The tab you are on stays beside it. Click the label again to unfold it.
5. To switch between the tabs, press <kbd>Ctrl+Tab</kbd>: a quick press goes back to the tab
   you were on before, and it reaches a tab in a folded group too.

The group and its fold come back after a restart; the console reconnects by itself if it was
connected (see [After a restart](#after-a-restart)).

**To watch the console beside the Live tab,** right-click its tab → **Move to new window**, and
drag that window where you want it. A tab in a window of its own leaves its group, so **This group** no longer
searches it. To bring it back, click **Move to main window** on that window's status line, then
right-click its tab → **Add to group** → *Run 12*.

---

## Opening and closing tabs

| To | Do |
|---|---|
| Open files | **File → Open files…** <kbd>Ctrl+O</kbd>, or drag them onto the main window. An archive or an Android bug report can open as several tabs, in a group of their own: see [Tab groups](#tab-groups) |
| Open&nbsp;a&nbsp;new&nbsp;live&nbsp;capture | **File → New live session** <kbd>Ctrl+T</kbd> |
| Open a tab from the tab row | **+** at the right of the tabs: **New live session**, **New serial session…** or **Open files…** |
| Close a tab | **File → Close tab** <kbd>Ctrl+W</kbd>, its **×**, or a middle-click on it |
| Close several tabs | Right-click a tab → **Close other tabs** or **Close tabs to the right**. The same menu has **Move tab left** / **Move tab right**, **Copy file path** and **Show in folder** |
| Bring back a tab you closed | **File → Reopen closed tab** <kbd>Ctrl+Shift+T</kbd>, for the last ten |

**Closing a Live tab or a console asks first** when its lines are not saved, since they cannot be
brought back:

- **Save log…** saves every line to a file you choose, then closes the tab.
- **Don't save** closes it.
- **Cancel** keeps it open.

Closing several at once, or quitting, asks once for them all. It does not ask when a recording or a
save already holds every line. If you exported only the lines a filter shows, it still asks.

**Reopen closed tab** brings back:

- **A file tab,** with its query. Its bookmarks, pins and place come back too, unless the file was
  rewritten since.
- **A Live tab that had a query, patterns or span pairs,** with those, but not its old lines. It
  captures again if it was capturing; if you had stopped it, press **Start capture**.

Each comes back in its group. A console's or a device's tab, a device file's editor, a bug report's
tab before its logs open, and a file that is gone do not come back.

**Opening a file that is already open:**

- **A log file** brings its tab to the front.
- **An archive of several files** shows its card again. The files already open are ticked and
  marked *open*; untick one to close its tab (see
  [Choose files from an archive](opening-logs.md#choose-files-from-an-archive)).
- **A bug report** opens again as another group.

A Live tab's dot is green while it captures, also while paused, and grey otherwise, such as while it is
stopped or waiting for its device. With every tab closed, a card stands where the log was, with
**New live session**, **New serial session…**, **Open files…** and your newest files under
**Recent**.

<details>
<summary>Rare cases: a tab that cannot come back, a file opened while the app starts</summary>

> If a tab cannot come back as the app starts, because of an error in the app, the window opens
> with the others and a message names it. It waits in **Reopen closed tab**, beside the last ten,
> and comes back as it was saved: a stopped Live tab stays stopped, and a console comes back too.
> A tab that cannot be reopened stays on the list, and a message says so.
>
> Opening a file from Explorer while the app runs, or is still starting, opens it in the window
> you have, if it is the same copy of the app. If that window still is not there after a minute, a card says the file was not opened:
> open it again once the window shows.

</details>

---

## Moving between tabs

| Key | Goes to |
|---|---|
| <kbd>Ctrl+PgDown</kbd>&nbsp;/&nbsp;<kbd>Ctrl+PgUp</kbd> | The next / previous tab on the row, past a folded group's tabs |
| <kbd>Ctrl+Tab</kbd>&nbsp;/&nbsp;<kbd>Ctrl+Shift+Tab</kbd> | **Recent tabs**, in the order you used them. A quick <kbd>Ctrl+Tab</kbd> goes back to the tab you used before. To pick another, keep <kbd>Ctrl</kbd> held after <kbd>Ctrl+Tab</kbd>: the list shows, <kbd>Tab</kbd> moves down it and <kbd>Shift+Tab</kbd> up, and letting go of <kbd>Ctrl</kbd> opens the tab chosen. <kbd>Ctrl+Shift+Tab</kbd> starts from the tab you used longest ago |
| <kbd>Ctrl+P</kbd> | **Go to tab…**: type a tab's name, or a group's, to find tabs |
| <kbd>Ctrl+Shift+P</kbd> | **Command palette**: the commands that can run now. If the window is wide enough for the search box at its top, a click on that lists the tabs too |

Drag a tab to move it along the row. When a log's tab comes to the front, its lines get
focus, so the arrow keys move through them. If focus was outside the tabs, such as in the dock or
a side panel, it stays there.

Tabs of the same name from different folders show their folder, to tell them apart.

---

## Two views of one file

Right-click a file's tab → **New view** opens a second tab on the same file. It starts with the
first tab's filter, then keeps its own: one tab can show only the log's error lines while the
other shows only one app's lines. To see both side by side, move one to a window of its own.

The two tabs share the file's bookmarks, notes, Summary and observations: a change in one shows in
the other right away, and closing one loses nothing. Pins are each tab's own.

On a Live tab the same item reads **New live session like this one**: a new tab on the same device
and buffer, with the tab's query, patterns and span pairs. It captures if this one does; a copy of
a stopped tab waits for **Start capture**. A serial console's tab has no second view.

---

## Tab groups

A group keeps tabs together under a label on the tab row, which can fold them.

Some groups make themselves:

| Opened | Its group |
|---|---|
| A bug report with two or more tabs | Its tabs, named like *Bug report 10-08 09:21* while the file still has adb's own name, else for the file |
| An Android device's tabs | Its Live tabs, its device tab and the files opened from it, once two are open, named for the device |
| An archive of several logs that the app did not save itself | Its logs, named for the archive. If you opened it from a device, they join the device's group |

Make your own from a tab's right-click menu: **Add to new group…**, **Add to group**, **Remove from
group**. Or drag a tab into a group. The app never moves a tab you placed: a group the app made
that you took apart stays apart until its tabs close, and a tab you took out of its group stays
out, after a restart too.

- **Click a group's label** to fold it to its name and how many tabs it hides (the tab you are on
  stays beside it, not counted); click again to unfold.
- **Drag the label** to move the whole group.
- **Right-click the label** for **Fold group** (or **Unfold group**), **Rename group…**, **Move
  group left**, **Move group right**, **Ungroup** and **Close the group's tabs**.

The **Command palette** (<kbd>Ctrl+Shift+P</kbd>) has these for the tab you are on, such as
**Rename this tab's group…**, **Ungroup this tab's group**, and **Add this tab to group:**
followed by each open group's name.

In a group the app made, a tab's name drops what the label already says: a Live tab in its
device's group reads *Live*. Point at the tab for its whole name.

---

## A tab in a window of its own

**Move to new window** (on the status line, the tab's right-click menu, or **Session → Move to new
window**) puts a log's or console's tab in a window of its own. The tab leaves its group. **Move
to main window**, on that window's status line, brings it back as the last tab, in no group.

A device's own tab cannot move, nor can a device file's editor or a bug report's tab before its
logs open.

**Closing the window closes its tab**, and asks first about a Live tab's or console's lines, as
closing the tab does.

The window has its own Patterns and **Selected line** panels, dock, Search page and focus mode,
and the tab keeps its query bar and Find. It has no tab row, and no search box at its top: press
<kbd>Ctrl+P</kbd> (**Go to tab…**) or <kbd>Ctrl+Shift+P</kbd> (**Command palette**) there instead.

If its log is opened again, such as after **View → Read as**, or when its file is written again or
is back, it opens again in this window. After a restart the
window comes back where it was, at its size, maximized again if it was.

---

## Focus mode

**View → Focus mode** (<kbd>F11</kbd>) shows the log full screen, with the dock below it if it is
open: no title bar, tab row, query row or status line. Side panels step aside and come back when
you leave; banners above the log stay.

- A tap of <kbd>Alt</kbd> shows the menus.
- <kbd>Ctrl+K</kbd>, or pointing at the top edge, shows the query bar above the log.
- <kbd>Ctrl+E</kbd> shows the Patterns panel, and <kbd>Ctrl+Shift+D</kbd> the **Selected line**
  panel, until you leave.
- <kbd>F11</kbd> leaves. <kbd>Esc</kbd> does too, after anything else it closes first, such as
  the Find bar.

Each window has its own focus mode. It is not kept after a restart.

---

## Back and Forward

**Go → Back** (<kbd>Alt+Left</kbd>) and **Go → Forward** (<kbd>Alt+Right</kbd>), or the mouse's
back and forward buttons, work much as in a browser: after a jump, Back returns to where you were,
with the same lines on screen and the same line selected. If the filter now hides that line, it
goes to the nearest one shown. A place whose lines or tab are gone is skipped.

A jump is a move that takes the log off the lines it was showing:

- **Go to line…**, <kbd>Ctrl+Home</kbd> or <kbd>Ctrl+End</kbd>
- the next or previous warning or error (<kbd>F8</kbd>, <kbd>Shift+F8</kbd>), or bookmark
  (<kbd>F2</kbd>, <kbd>Shift+F2</kbd>)
- Find
- a click on a line in a list, such as Search's
- a jump to another tab's line, always, so Back can bring another tab or window forward

Your own moves (arrow keys, scrolling, a click) are not kept. On a device tab's **Files** page,
these keys and buttons go through its folders instead.

<details>
<summary>How many places Back keeps, and a jump you moved on from</summary>

> The app keeps the last 50 places across all its tabs and windows; each jump uses two: where it
> left, and where it went. A jump within the lines already on screen is not kept. If you moved on
> yourself after a jump, Back first goes to the line you jumped to.

</details>

---

## After a restart

The app comes back with most of the tabs you had open, and the one you were on in front if it was
kept. Groups come back folded as they were.

Each file tab comes back with its query, patterns, pins, the line at its top, the line you were
on, and the runs of repeated lines you folded or unfolded. If the file was rewritten, its place
and pins go.

| Tab | After a restart |
|---|---|
| A&nbsp;Live&nbsp;tab | It comes back without its lines, for the same device and buffer, with its query, patterns and span pairs. **It starts capturing by itself once the device is there, unless you had stopped it.** One you stopped comes back stopped and asks its device nothing until you press **Start capture** |
| A&nbsp;serial&nbsp;console | It comes back without its lines. **It connects by itself as the app starts if it was connected, connecting or waiting for its connection.** If you had disconnected it, or the app had stopped trying to open it, it stays disconnected |
| A device's or an SSH unit's own tab | It is not kept: open it again with **Device → Open device tab** |
| A device file's editor, or a bug report's tab before its logs open | It is not kept |

> [!WARNING]
> **A console that connects by itself can restart its board.** Opening a serial port raises its
> DTR signal, unless it is unticked under **On while open**, and some boards restart when it
> changes. To keep a console from connecting as the app starts, press **Disconnect** or close its
> tab before you close the app. See [Connect to a board](serial-consoles.md#connect-to-a-board).
