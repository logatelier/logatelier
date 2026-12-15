# Keyboard shortcuts

In the app, **Help → Keyboard shortcuts** lists most of the app's keys, with a search
field: type a word to find it, or press <kbd>Alt+K</kbd> and then a key to see what it does.
It leaves out most of the keys of two sections here,
[On the Files page](#on-the-files-page) and [In the Terminal](#in-the-terminal). The menus show a command's key beside it, if it has
one.

**What a key does depends on where the keyboard is.** In a text field, a list or the
Terminal, a key can do something else: in the Notes list, for example, <kbd>F2</kbd> edits
a note. A key also does nothing when its command cannot run, such as <kbd>F5</kbd> on a
file's tab.

| Topic | Sections |
|---|---|
| **Menu&nbsp;commands** | [Files and tabs](#files-and-tabs) · [Moving around the log](#moving-around-the-log) · [Finding and filtering](#finding-and-filtering) · [Marking lines](#marking-lines) · [Copying and undoing](#copying-and-undoing) · [Live capture](#live-capture) · [Panels and pages](#panels-and-pages) · [View](#view) |
| **Keys in places** | [In the log](#in-the-log) · [In the Patterns panel](#in-the-patterns-panel) · [In the lists](#in-the-lists) · [In the Fieldbook section](#in-the-fieldbook-section) · [Notes and Timeline](#notes-and-timeline) · [On the Files page](#on-the-files-page) · [On the Manage decoders card](#on-the-manage-decoders-card) · [Tabs and toasts](#tabs-and-toasts) · [In the Terminal](#in-the-terminal) |

---

## Files and tabs

| Key | Does |
|---|---|
| <kbd>Ctrl+O</kbd> | Open files |
| <kbd>Ctrl+T</kbd> | New live session |
| <kbd>Ctrl+S</kbd> | Save (greyed when the tab's lines are already in a file of their own, such as a log file you opened) |
| <kbd>Ctrl+Shift+S</kbd> | Save as |
| <kbd>Ctrl+W</kbd> | Close tab |
| <kbd>Ctrl+Shift+T</kbd> | Reopen closed tab |
| <kbd>Ctrl+PgDown</kbd>&nbsp;/&nbsp;<kbd>Ctrl+PgUp</kbd> | Next / previous tab |
| <kbd>Ctrl+Tab</kbd>&nbsp;/&nbsp;<kbd>Ctrl+Shift+Tab</kbd> | Recent tabs. A quick <kbd>Ctrl+Tab</kbd> goes back to the tab before. Keep <kbd>Ctrl</kbd> held to see the list: <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd> move down / up it, and letting go of <kbd>Ctrl</kbd> opens the tab chosen |
| <kbd>Ctrl+P</kbd> | Go to tab |
| <kbd>Ctrl+Shift+P</kbd> | Command palette |
| <kbd>Ctrl+,</kbd> | Preferences |
| <kbd>Ctrl+Q</kbd> | Exit |

---

## Moving around the log

| Key | Does |
|---|---|
| <kbd>Ctrl+G</kbd> | Go to line |
| <kbd>Ctrl+Home</kbd>&nbsp;/&nbsp;<kbd>Ctrl+End</kbd> | Oldest / newest line. On a Live tab, <kbd>Ctrl+End</kbd> also turns **Auto-scroll** on |
| <kbd>F8</kbd> / <kbd>Shift+F8</kbd> | Next / previous warning, error or crash line among those shown |
| <kbd>F2</kbd> / <kbd>Shift+F2</kbd> | Next / previous bookmark |
| <kbd>F4</kbd> / <kbd>Shift+F4</kbd> | Next / previous pattern line |
| <kbd>F7</kbd> / <kbd>Shift+F7</kbd> | Next / previous span |
| <kbd>Alt+Left</kbd> / <kbd>Alt+Right</kbd>, or the mouse's or keyboard's back and forward buttons | Back / forward |
| <kbd>F6</kbd> / <kbd>Shift+F6</kbd> | Next / previous pane |

---

## Finding and filtering

| Key | Does |
|---|---|
| <kbd>Ctrl+K</kbd> | Focus the query bar |
| <kbd>Alt+Down</kbd> | Saved and recent queries, in the query bar |
| <kbd>Ctrl+Space</kbd> | Complete a query field |
| <kbd>F1</kbd> | The query language, under the field |
| <kbd>Ctrl+F</kbd> | Find. With words selected in the log, it finds those words |
| <kbd>F3</kbd> / <kbd>Shift+F3</kbd> | Find next / previous |
| <kbd>Enter</kbd> / <kbd>Shift+Enter</kbd> | Find next / previous, in the find bar |
| <kbd>Alt+C</kbd> / <kbd>Alt+W</kbd> / <kbd>Alt+R</kbd> | Match case / whole word / regular expression, in the find bar |
| <kbd>Alt+Down</kbd>, or <kbd>↑</kbd> / <kbd>↓</kbd> | Recent searches, in the find bar |
| <kbd>Ctrl+Shift+F</kbd> | Search the log |

---

## Marking lines

| Key | Does |
|---|---|
| <kbd>Ctrl+F2</kbd> | Toggle bookmark |
| <kbd>Alt+P</kbd> | Toggle pin |
| <kbd>Ctrl+Shift+N</kbd> | Add note |
| <kbd>Ctrl+M</kbd> | Add observation |
| <kbd>Enter</kbd>&nbsp;or&nbsp;<kbd>Ctrl+Shift+[</kbd> | Fold or unfold repeated lines (on some keyboard layouts, <kbd>[</kbd> needs <kbd>AltGr</kbd>, and the second may not work) |

---

## Copying and undoing

| Key | Does |
|---|---|
| <kbd>Ctrl+C</kbd> | Copy, as the log shows the lines |
| <kbd>Ctrl+Shift+C</kbd> | Copy as → Line as written |
| <kbd>Ctrl+Z</kbd> | Undo what a message on screen offers to undo. In a text field, undo your typing |

---

## Live capture

| Key | Does |
|---|---|
| <kbd>F5</kbd> | Start / stop capture; on a serial console, connect / disconnect |
| <kbd>Ctrl+Shift+Space</kbd> | Pause |
| <kbd>F9</kbd> | Record |
| <kbd>Ctrl+L</kbd> | Clear view |

---

## Panels and pages

| Key | Does |
|---|---|
| <kbd>Ctrl+E</kbd> | Patterns panel |
| <kbd>Ctrl+Shift+D</kbd> | Selected line panel |
| <kbd>Ctrl+J</kbd> | Show or hide the dock |
| <kbd>Ctrl+Shift+A</kbd> | Analyze |
| <kbd>Ctrl+Shift+B</kbd> | Bookmarks |
| <kbd>Ctrl+Shift+O</kbd> | Notes |
| <kbd>Ctrl+Shift+M</kbd> | Timeline |
| <kbd>Ctrl+Shift+I</kbd> | Spans |
| <kbd>Ctrl+Shift+U</kbd> or <kbd>Ctrl+`</kbd> | Terminal |
| <kbd>Ctrl+Shift+PgDown</kbd> / <kbd>Ctrl+Shift+PgUp</kbd> | Next / previous dock page |

The key of the page the dock already shows keeps that page and puts the keyboard there.
<kbd>Ctrl+J</kbd>, **Dock** or the dock's ✕ closes the dock. On some keyboard
layouts, such as German, <kbd>Ctrl+`</kbd> does not work: use <kbd>Ctrl+Shift+U</kbd>.

---

## View

| Key | Does |
|---|---|
| <kbd>F11</kbd> | Focus mode. <kbd>Esc</kbd> or <kbd>F11</kbd> leaves it |
| <kbd>Ctrl++</kbd> or <kbd>Ctrl+=</kbd> | Zoom in |
| <kbd>Ctrl+-</kbd> | Zoom out |
| <kbd>Ctrl+0</kbd> | Reset zoom |

---

## In the log

| Key | Does |
|---|---|
| Double&#8209;click&nbsp;/&nbsp;triple&#8209;click | Select a word / the whole line |
| <kbd>Alt</kbd>+drag | Select a column block (not with **Wrap long lines** on) |
| <kbd>Shift+↑</kbd> / <kbd>Shift+↓</kbd> | Choose lines |
| <kbd>Ctrl+A</kbd> | Choose every line shown |
| <kbd>Ctrl+↑</kbd> / <kbd>Ctrl+↓</kbd> | Scroll a line, staying on yours |
| <kbd>Enter</kbd> / <kbd>Space</kbd> | Fold or unfold repeated lines |
| <kbd>Shift+F10</kbd>&nbsp;or&nbsp;the&nbsp;Menu&nbsp;key | The line's right-click menu. With no line chosen, the first line shown whole becomes the one you are on |
| <kbd>Esc</kbd> | Close the find bar, then clear the selection |

---

## In the Patterns panel

| Key | Does |
|---|---|
| <kbd>↑</kbd> / <kbd>↓</kbd> | Move between patterns |
| <kbd>Space</kbd> | Switch a pattern on or off |
| <kbd>F</kbd>,&nbsp;or&nbsp;<kbd>Alt</kbd>+click&nbsp;its&nbsp;box | Only this pattern on. A second <kbd>Alt</kbd>+click turns the others back on as they were; <kbd>F</kbd> does not |
| <kbd>Enter</kbd> | Edit a pattern; on a group, fold or open it |
| <kbd>Del</kbd> | Delete the chosen patterns. **On a group, delete the group and all its patterns.** Both have **Undo** |
| <kbd>←</kbd> / <kbd>→</kbd> | Fold / open a group |
| <kbd>F2</kbd> | Rename a group; on a pattern, edit it |
| <kbd>Ctrl+C</kbd> / <kbd>Ctrl+V</kbd> | Copy / paste patterns or a group |

---

## In the lists

| Key | Where | Does |
|---|---|---|
| <kbd>Enter</kbd> | Analyze, Search, Bookmarks, Notes, Timeline, SELinux | Shows the line in the log |
| <kbd>Enter</kbd>&nbsp;/&nbsp;<kbd>Ctrl+Enter</kbd> | Spans | Shows the selected spans in the log / in the whole log |
| <kbd>Ctrl+Home</kbd>&nbsp;/&nbsp;<kbd>Ctrl+End</kbd> | Analyze, Search | First / last line |
| <kbd>Del</kbd> | Bookmarks, Notes, Timeline | Removes the ones selected. On the Timeline, only when every row selected is an observation of yours |
| <kbd>F2</kbd> | Notes, Timeline | Edits a note or an observation |
| <kbd>Ctrl+C</kbd>&nbsp;/&nbsp;<kbd>Ctrl+Shift+C</kbd> | Bookmarks | Copies the chosen bookmarks' lines as the log shows them / as written |
| <kbd>Enter</kbd> / <kbd>F2</kbd> | Saved&nbsp;and&nbsp;recent&nbsp;queries&nbsp;<kbd>Alt+Down</kbd> | Uses the query / renames a saved one, or names a recent one |
| <kbd>Shift+Del</kbd> | Saved and recent queries <kbd>Alt+Down</kbd>, the Library's **Show all** | Removes the one chosen. <kbd>Del</kbd> only edits the filter |
| <kbd>Ctrl+Z</kbd> | Saved and recent queries, the Library's **Show all** | Brings back the last one removed, while the list is open |
| <kbd>Esc</kbd> | Any dock page but the Terminal | Closes the dock, unless the page uses it first: to close a find bar or a note's editor, clear a selection, let go of a moment kept in a chart, or go back |

---

## In the Fieldbook section

In the **Selected line** panel, under the message.

| Key | Does |
|---|---|
| <kbd>↑</kbd> / <kbd>↓</kbd> | Move between fields |
| <kbd>→</kbd> | Open a group, or go into it |
| <kbd>←</kbd> | Close a group, or go out of it |
| <kbd>Enter</kbd>,&nbsp;or&nbsp;a&nbsp;double&#8209;click | Open or close a group |
| <kbd>Ctrl+C</kbd> | Copy the chosen field, or a group with everything in it |
| <kbd>Shift+F10</kbd> | The field's menu: **Copy**, **Copy value**, **Copy bytes**, **Copy description**, **Copy all fields**, **Clear selection**, **Show descriptions** |

---

## Notes and Timeline

| Key | Does |
|---|---|
| <kbd>Ctrl+Enter</kbd> | Save a note, in its editor |
| <kbd>Esc</kbd> | Close the editor without saving |
| <kbd>Ctrl+K</kbd> | In the Summary: link the log's current line |
| <kbd>Ctrl</kbd>+click | In the Summary: show a link's line |
| <kbd>Ctrl+C</kbd> | On the Timeline: copy the selected rows |

---

## On the Files page

On a device tab's **Files** page, some keys do the page's own work:

| Key | Does |
|---|---|
| <kbd>Ctrl+L</kbd> | The folder field: type or paste a path |
| <kbd>Enter</kbd> | Opens a folder, or a file as a log |
| <kbd>Backspace</kbd> or <kbd>Alt+Up</kbd> | Up one folder |
| <kbd>Alt+Left</kbd> / <kbd>Alt+Right</kbd> | Back / forward through the folders you went to |
| <kbd>Ctrl+F</kbd> | Search folder |
| <kbd>F5</kbd> | Refresh |
| <kbd>Ctrl+E</kbd> | Edit the selected file |
| <kbd>Ctrl+U</kbd> | Push to device |
| <kbd>Ctrl+Shift+N</kbd> | New folder |
| <kbd>F2</kbd> | Rename |
| <kbd>Del</kbd> | Delete |
| <kbd>Ctrl+C</kbd> | Copy the selected paths |

In a file's editor (<kbd>Ctrl+E</kbd>), the menus' keys do the editor's work:
<kbd>Ctrl+S</kbd> saves it to the device, and <kbd>Ctrl+F</kbd>, <kbd>F3</kbd> /
<kbd>Shift+F3</kbd> and <kbd>Ctrl+G</kbd> find and go to a line, as in a log.

---

## On the Manage decoders card

**File → Manage decoders…**:

| Key | Does |
|---|---|
| <kbd>↓</kbd> | From the filter into the list |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Move between decoders |
| <kbd>Enter</kbd>,&nbsp;or&nbsp;a&nbsp;double&#8209;click | Open a decoder in **Decode a value** |
| <kbd>Space</kbd> | Turn a file's or folder's labels on or off |
| <kbd>→</kbd> / <kbd>←</kbd> | Open a file or folder, or go to the first row in it / fold it or go up to it |
| <kbd>Del</kbd> | Delete your decoder, or remove the file |
| <kbd>Shift+F10</kbd> | The row's menu: open, remove |
| <kbd>Ctrl+Z</kbd> | Bring back the last one |

---

## Tabs and toasts

| Key | Does |
|---|---|
| <kbd>Esc</kbd>, while dragging a tab or a group | Puts it back |
| <kbd>Esc</kbd>, in the Recent tabs list | Stays in your tab |
| <kbd>Tab</kbd> | Reaches a toast's buttons |
| <kbd>Esc</kbd>, on a toast | Closes it |

---

## In the Terminal

In a device's shell or a serial console's terminal, most keys go to the device or the
board, <kbd>Ctrl+C</kbd> and <kbd>Esc</kbd> too. <kbd>Ctrl+C</kbd> usually stops what runs
there, and drops the rest of a paste still being sent; it does not copy. The terminal's own
keys:

| Key | Does |
|---|---|
| <kbd>Ctrl+Shift+C</kbd> | Copy |
| <kbd>Ctrl+Shift+V</kbd>&nbsp;or&nbsp;<kbd>Shift+Insert</kbd> | Paste. A pasted line waits for your Enter; on a board, several lines go to the command line first, while it is on |
| <kbd>Shift+PgUp</kbd>&nbsp;/&nbsp;<kbd>Shift+PgDown</kbd> | Scroll back / forward |

To put the terminal away, <kbd>F6</kbd> takes the keyboard out of it; then
<kbd>Ctrl+J</kbd> or the dock's ✕ closes the dock.

These keys of the app's still work there: <kbd>Ctrl+Tab</kbd>, <kbd>Ctrl+PgDown</kbd> /
<kbd>Ctrl+PgUp</kbd>, <kbd>F6</kbd>, <kbd>F11</kbd>, <kbd>Alt+F4</kbd>, keys with
<kbd>Ctrl+Shift</kbd>, and any key the terminal sends nothing for, such as
<kbd>Ctrl+,</kbd> and the zoom keys. Others go to the device, such as <kbd>Ctrl+W</kbd>,
<kbd>Ctrl+F</kbd> and <kbd>F5</kbd>.
