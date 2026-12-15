# Bookmarks, notes and sharing

While you capture or read a log, you mark what matters and write down what you see, then send the
log on. LogAtelier has a tool for each part. Your words never go into the log's own lines: a
`.zip` the app saves carries them inside it, beside the log, and for any other file they stay on
this PC.

- **An observation** marks a moment in the run with a one-line title, such as when you saw
  something happen: *Screen froze after the second tap*.
- **The Summary** is one text pad per log for your words in full, such as the steps that led to an
  issue, or what you found.
- **A note** explains one line or a few, for whoever reads the log: *Pairing fails here after the
  scan times out*.
- **A bookmark** marks a line for you to come back to.
- **A pin** keeps a line in sight while you scroll, to compare it with another.

<p align="center">
<img src="../images/bookmarks.png" alt="Three bookmarked lines, listed on the Bookmarks page under the log" width="100%">
</p>

| | Observation | Summary | Note | Bookmark | Pin |
|---|---|---|---|---|---|
| **Marks** | A&nbsp;moment | The&nbsp;whole&nbsp;log | One&nbsp;line&nbsp;or&nbsp;a&nbsp;few | A&nbsp;line | A&nbsp;line,&nbsp;kept&nbsp;in&nbsp;sight |
| **Holds&nbsp;words** | One line | Yes | Yes | No | No |
| **In a `.zip` or `.7z` the app saves** | Yes | Yes | Yes | No | No |
| **Back when you open the file again** | Yes | Yes | Yes | Yes,&nbsp;on&nbsp;this&nbsp;PC | Its&nbsp;tab&nbsp;only |

A pin comes back only in the tab it was in, also after a restart or **Reopen closed tab**.

| To | See |
|---|---|
| Add what you found to a log | [Add your findings to a log](#add-your-findings-to-a-log) |
| Mark a moment, or list the run's moments | [Observations and the Timeline](#observations-and-the-timeline) |
| Write your findings in full | [The Notes page and its Summary](#the-notes-page-and-its-summary) |
| Explain a line | [Notes on lines](#notes-on-lines) |
| Come back to a line, or keep one in sight | [Bookmarks](#bookmarks) · [Pinned lines](#pinned-lines) |
| Copy lines or notes | [Copying lines](#copying-lines) · [Copying notes](#copying-notes) |
| Save a log, or export some of its lines | [Save, Save as and Export](#save-save-as-and-export) |
| Send a saved log without your own words | [Make a copy to share](#make-a-copy-to-share) |

---

## Add your findings to a log

Say a tester sends you `trip.zip`, a recording with their observations and Summary, and you
find what went wrong. To have your notes signed, first set **Preferences → General → Your name
(for notes)**.

<p align="center">
<img src="../images/notes.png" alt="An observation in the log, a note on a line, and the Summary on the Notes page" width="100%">
</p>

1. Open it with **File → Open files…** (<kbd>Ctrl+O</kbd>). Their observations show as rows of
   their own, each with a flag, and the **Timeline** page (<kbd>Ctrl+Shift+M</kbd>) lists them with
   their times. Their Summary is on the **Notes** page (<kbd>Ctrl+Shift+O</kbd>).
2. As you read, bookmark the lines you want to come back to: press <kbd>Ctrl+F2</kbd> on each
   (**Edit → Toggle bookmark**). <kbd>F2</kbd> goes to the next bookmark.
3. On the line that shows the cause, press <kbd>Ctrl+Shift+N</kbd>, write in the **Line notes**
   panel, such as *Pairing fails here after the scan times out*, and press <kbd>Ctrl+Enter</kbd>.
4. On the **Notes** page, add what you found to the **Summary**. <kbd>Ctrl+K</kbd> there writes the
   line selected in the log as a link, which the reader can <kbd>Ctrl</kbd>+click to show its line.
5. Send `trip.zip` back as it is. The app writes your notes and Summary into it within a second or
   so of each change, so the tester sees them when they open it. Your bookmarks stay on your
   PC: to share the lines you bookmarked, choose **Edit → Copy bookmarked lines** and paste them.

**If you were sent a plain file instead,** such as a `.txt`, your words are kept on this PC, not in
it. To send them, choose **File → Save as…** (<kbd>Ctrl+Shift+S</kbd>) and save a `.zip`.

---

## Observations and the Timeline

An observation is a one-line title between two lines, for a moment in the run you want to find
again: *Pressed Play on the head unit*. You can add one while capturing or while reading any log.

- <kbd>Ctrl+M</kbd> (**Edit → Observation → Add observation…**) puts one after the line you are
  on, which must be in view: on a moving capture, press the **Pause** button
  (<kbd>Ctrl+Shift+Space</kbd>) first and click a line. It shows as a row of its own, with a flag,
  your words and the log's time at that line.
- To mark the moment now and write later, press **Add** with no words: the row shows as
  *Observation 1*. When you have a moment, right-click it → **Observation → Edit observation…** and
  write its words.
- Its words are one line, up to 500 characters. Past that, the card says *At most 500 characters*
  and its button is greyed. For the details, use the
  [Summary](#the-notes-page-and-its-summary): write the observation's title there, then the
  details below it, so the reader knows which moment they belong to.
- Observations stay in view whatever the filter shows. When no line matches the filter, a
  *No lines match* card shows in the middle of the log and can hide the observations behind it.
- It is not a line of the log: Copy, the line numbers and the status line's count of lines skip it.
- <kbd>Ctrl+F</kbd> finds its words, in the log's order among the lines it finds. It does not find
  the time shown after them.
- Right-click its row → **Observation** → **Edit observation…** or **Remove observation**.

**View → Dock pages → Timeline** (<kbd>Ctrl+Shift+M</kbd>) lists the run in the log's order: your
observations, your device actions (the rows the app adds to a Live tab when you use the app to
change something on the device it captures, such as a property set, files pushed or deleted, or a
reboot asked for), and on a live capture the device going away and coming back. <kbd>Enter</kbd>
shows a row in the log; <kbd>Ctrl+C</kbd> copies the selected rows, a line each. On this
page, <kbd>F2</kbd> edits an observation, <kbd>Del</kbd> removes the selected ones
with **Undo**, and **Search the timeline** narrows the list. The Analyze list shows the same rows
between the lines it lists: see [The Analyze list](patterns-analyze-library.md#the-analyze-list).

---

## The Notes page and its Summary

**View → Dock pages → Notes** (<kbd>Ctrl+Shift+O</kbd>) has two parts: the **Summary**, and the list
of the tab's notes.

**The Summary** is one text pad per log for your own words in full, kept with the notes.
<kbd>Ctrl+K</kbd> (**Insert link**) writes the line selected in the log as a link, such as
`L12,345 02:13:58.640`; <kbd>Ctrl</kbd>+click a link to show its line. It holds up to 256 KB of
text. A paste that would exceed that is not made, and the status line says *Not pasted: the Summary holds at
most 256 KB.* While the tab is still loading, the pad says *The Summary appears once this tab has
loaded.*

**The list** shows the tab's notes in log order, each with its lines, who wrote it and when. Search
them by words or name.

| Key | Does |
|---|---|
| <kbd>Enter</kbd> | Shows the note's lines in the log |
| <kbd>F2</kbd> | Edits it |
| <kbd>Del</kbd> | Removes the selected notes, with **Undo** |
| <kbd>Ctrl+C</kbd> | Copies them with their lines |

A row says when its lines do not show in the log: **hidden by the filter**, **line changed** (its
line was not found in the file; the note can be read and deleted, not edited), or **no longer in
the tab** (a live capture let it go).

**On a live capture,** notes, observations and the Summary last only as long as the tab, unless
you record or save it. A recording saves them with its lines, and so do the files that
**Keep dropped lines on disk** writes (see [How many lines a tab keeps](live-capture.md#how-many-lines-a-tab-keeps)). A note only on the app's own rows, such as one saying the device disconnected, is in no
file. Closing the tab asks first about the lines, notes, observations and Summary that no
recording or saved file keeps.

<details>
<summary>A recording opened while its Live or console tab is still open</summary>
<p></p>

> Open a recording that a Live or Serial tab still keeps (**File → Open files…** or **Open
> recent**), and it shows that tab's bookmarks, notes and observations on its lines. What you add
> in either tab shows in the other. Its Summary follows the Live tab's, with links to its own
> lines, until you type in it; then it is the recording's own. A file of dropped lines does the
> same for notes and observations, keeping its own bookmarks.
>
> When the Live tab closes, the recording's tab opens again from its file at the same place,
> *rec.zip opened again from its file*, with what you changed in it. While the Live tab keeps the
> recording, nothing else can be written over it: **Record** into its name from another tab, or an
> export saved over it, is refused with a card that names the tab.

</details>

---

## Notes on lines

A note is your words on one line or a few, to explain them: *Pairing fails here after the scan
times out.*

1. Select the line, or the lines it is about. The note covers every line from the first one you
   selected to the last, including lines between them that the filter hides, up to 1,000 lines.
   Past that, it covers the first 1,000, and the panel says so.
2. Press <kbd>Ctrl+Shift+N</kbd> (**Edit → Add note…**, or right-click → **Add note…**).
3. The **Line notes** panel opens at the right of the log, if it is not open already. Write the note
   there and press <kbd>Ctrl+Enter</kbd>.

In the log a note is a slim bar beside the line numbers; point at it to read the note, or the first
600 characters of a long one. Select one of its lines and the note shows whole in the **Line
notes** panel. Double-click it there to edit or delete it. The panel's **+** button adds another
note to the line. Its **×** closes the panel, and **View → Line notes panel** opens it again.

- **View → Notes on lines** hides the bars and notes, and shows them again.
- Notes are signed with **Preferences → General → Your name (for notes)**, and unsigned until you
  set one.
- A note holds up to 16 KB of text. Past that, a line under the words says so, such as *At most
  16 KB – this note is 20 KB*, and **Save** is greyed until it is shorter.
- A log's notes and Summary cannot take more than 4 MB together. A save past that is refused –
  *Couldn't save the notes: they're over 4 MB – shorten or delete some.* The tab keeps them, and
  saves them at your next change once they fit.

**Where they are kept:** a plain file's notes are kept on this PC, never written beside the file or
into it. A `.zip` or `.7z` the app saved keeps them inside it, unless a newer version of the app
wrote notes there: then yours stay on this PC. If the file changes, each note looks for its lines
near their old place, by their text. One it cannot find is kept, and the Notes page marks it **line
changed**.

<details>
<summary>When notes cannot be written, or the file changes under them</summary>
<p></p>

> - If the note is deleted while you edit it, such as in another tab of the same file, the editor
>   keeps your words and says *This note was deleted – Save adds it back*.
> - If the app cannot write the notes into its `.zip` or `.7z`, such as a file marked Read-only, the
>   tab says so at once. It keeps them and saves them at your next change, once the file can be
>   written. Closing the tab tries once more, then asks before they are lost. Observations are kept
>   the same way.
> - If another copy is put in the file's place while its tab is open, such as yours sent back to
>   you with someone's notes, the copy wins and nothing is written over it. The tab opens it again
>   with its notes, keeping your place and bookmarks on the same lines, and adds the notes you
>   had not saved yet. A note changed in both is kept twice, yours beside theirs: *1 note changed
>   here and in the file – both kept*. A copy another tool made is only read, and the tab says your
>   notes since are not saved; closing then asks about them.
> - If the notes kept for a file cannot be read, for example because they are damaged, the app never
>   writes over them. The tab says so as it opens, ending *changes to them aren't saved*.

</details>

---

## Bookmarks

| To | Do |
|---|---|
| Bookmark a line, or remove its bookmark | Click left of its number (on a folded run, right of the arrow), or <kbd>Ctrl+F2</kbd> (**Edit → Toggle bookmark**) |
| Bookmark several | Select up to 1,000 lines, then <kbd>Ctrl+F2</kbd>, or right-click → **Bookmark N lines** |
| Go to the next / previous | <kbd>F2</kbd> / <kbd>Shift+F2</kbd> (**Go → Next bookmark**, **Previous bookmark**). Past the last, back to the first. Bookmarks the filter hides are skipped |
| List them | **View → Dock pages → Bookmarks** <kbd>Ctrl+Shift+B</kbd> |
| Bookmark every line the tab's Search page found | **Edit → Bookmark all search lines**. If there are more than 10,000, none are bookmarked |
| Copy the bookmarked lines | **Edit → Copy bookmarked lines**, whatever the filter shows, or **Edit → Copy bookmarked lines as** for another form, such as **Redacted** |

A bookmarked line has a dot by its number. It also has a notch on the scrollbar, even while a
filter hides the line. Click a notch to go to its line; if the filter hides it, the app asks to
clear the filter first.

The **Bookmarks** page lists each with its tag and message, and how long after the one before it
came. **Search bookmarks** narrows the list to those whose tag or message holds what you type.
Double-click one, or press <kbd>Enter</kbd>, to go to it; if the filter hides it, the status line
says so and nothing else happens. <kbd>Del</kbd> removes the ones selected; removing several at
once offers **Undo**.

**Bookmarks are yours alone:** a file's bookmarks are kept on this PC, not in the file, and are
there again when you open it.

<details>
<summary>How bookmarks are kept</summary>
<p></p>

> The app keeps such records for up to 2,000 logs and drops the oldest first, but never a record
> that also holds your notes or observations. New lines at the end of the file, as a log that is
> still being written gets, keep them; if the lines already there change, they are lost. A file you
> move or rename keeps them, found again by its content. A copy of it starts with them, and from
> then on each keeps its own. The same goes for a `.zip` the app saved, a `.dlt.gz`, and each file
> of several opened as one log (**File → Open as one tab…**).
>
> A log keeps up to 100,000 bookmarks. A click or key that would exceed that adds none, and the
> status line says *No bookmarks added: a log keeps 100,000 bookmarks at most*.

</details>

---

## Pinned lines

A pin keeps a line in sight while you scroll, to compare it word by word with another line far
below: a request and its answer, two builds' versions.

- <kbd>Alt+P</kbd> (**Edit → Toggle pin**, or right-click → **Pin line**) pins the line you are on,
  or the lines selected. A tab holds up to 20 pins; a selection that would go past 20 pins none.
- Pinned lines sit in a strip under the column titles, in log order, in the log's own columns. A
  filter never hides them.
- Click a line's pin, or press <kbd>Alt+P</kbd> on it, to unpin it. Right-click the strip for
  **Unpin line** and **Unpin all**.

Pins are not bookmarks: they are not on the Bookmarks page or in a saved file. A file's tab keeps
them across restarts.

---

## Copying lines

| Copy | Gives |
|---|---|
| **Edit&nbsp;→&nbsp;Copy**&nbsp;<kbd>Ctrl+C</kbd> | What is selected, as the log shows it: the words, or whole lines in your columns. Whole lines also go on the clipboard as written, hidden columns too, in a format for pasting back into this app |
| **Copy&nbsp;as&nbsp;→&nbsp;Line&nbsp;as&nbsp;written**&nbsp;<kbd>Ctrl+Shift+C</kbd> | The lines as the file or device wrote them, spacing included. A binary `.dlt` holds no text, so its lines are copied as the app reads them |
| **Copy&nbsp;as&nbsp;→&nbsp;Redacted** | The lines as written, with the private values the app recognises masked. It does not find them all, so read the copy before you share it. See [Your data](your-data.md#what-redacted-masks) |
| **Copy&nbsp;as&nbsp;→&nbsp;Message&nbsp;only** | The messages alone |
| **Copy&nbsp;as&nbsp;→&nbsp;Line&nbsp;with&nbsp;package** | Each line with its package name, where it is known. Greyed when no line has one, and on a log read as plain text |
| **Copy&nbsp;as&nbsp;→&nbsp;Line&nbsp;as&nbsp;threadtime** | Each line in logcat's `threadtime` form. Greyed on a DLT log, and where the lines have no date and time |
| **Copy&nbsp;as&nbsp;→&nbsp;Markdown&nbsp;table** | The lines as a Markdown table: a heading row with the fields' names, then a row for each line |

**Copy as** is on the right-click menu and in the **Edit** menu; **Edit → Copy bookmarked lines
as** offers the same forms, except the notes ones, for the bookmarked lines. A copy takes up to
100,000 lines.

- **While a list in the dock has focus,** such as the Search or Analyze list, the **All
  tabs** list or a comparison's bands, **Copy**, **Copy as** and their keys take that list's chosen
  lines, not the log's.
- **A folded run of repeated lines,** with **Copy** or any **Copy as**, copies every line in it that
  the log shows: under a filter, only the lines the filter keeps.
- **If the file changed on disk** since the tab read it, or cannot be read any more, nothing is
  copied and the status line says why, such as *Nothing copied: f.txt was rewritten on disk*.

A line pasted into the query bar of the same kind of log becomes a query for lines like it: an
Android line's tag and message, or a DLT line's APID, CTID and payload.

---

## Copying notes

On lines with a note, **Copy as** also offers the notes: each one's words in full, its lines, when
it was written and, if it is signed, by whom:

| Copy as | For |
|---|---|
| **Notes&nbsp;–&nbsp;Formatted** | Formatted text and Markdown together; the program you paste into takes one of them |
| **Notes&nbsp;–&nbsp;Jira&nbsp;wiki** | A Jira Server or Data Center text field |
| **Notes&nbsp;–&nbsp;Plain&nbsp;text** | Anywhere, with no markup |

When a note is on more than 12 lines, only its first 10 lines and its last 2 are copied, with the
note's words in full. If the filter hides some of the note's lines, they are copied too, unless
that cut leaves them out. Nothing is masked. The Summary is not part of it: copy it from its own
page.

---

## Save, Save as and Export

| Command | Writes |
|---|---|
| **File&nbsp;→&nbsp;Save…**&nbsp;<kbd>Ctrl+S</kbd> | Every line the tab holds, whatever the filter shows, for lines not yet in a file of their own, such as a live capture or a serial console. Greyed when they already are, such as a log file you opened |
| **File&nbsp;→&nbsp;Save&nbsp;as…**&nbsp;<kbd>Ctrl+Shift+S</kbd> | A copy of every line the tab holds, whatever the filter shows, from any tab |
| **File&nbsp;→&nbsp;Export&nbsp;filtered&nbsp;lines…** | The lines the query in the filter field finds. Greyed while the field is empty |
| **Edit → Export selected lines…**, or right-click → **Export N lines…** | The lines selected. The count is of lines: a folded run counts all its lines the log shows, and an observation's row none, so the item is greyed there |

**Export filtered lines…** writes the lines of the query in the field. If its filter is still
running when you press **Save**, the export waits for it; after a moment, a message says *Waiting
for the filter…*, with **Cancel**. **Save…** and **Save as…** write every line, whatever the
filter. The message when it is done says how many lines the file holds.

The file's ending picks the format. Type a name without one, and the save dialog's file type adds
it; that type starts on the one **Preferences → General → Save and export as** picks. To send a
log with your notes, save it as a `.zip` or `.7z`.

| Format | Holds |
|---|---|
| `.zip`&nbsp;(the&nbsp;default)&nbsp;or&nbsp;`.7z` | The log, with its notes, Summary, observations, device actions and package names inside. Of filtered or selected lines, see below |
| **Log&nbsp;only**&nbsp;`.txt` | The lines alone. What a `.zip` would have with them stays on this PC, so it is back when you open the file here. If there is any, the message ends *kept on this PC, not in the file* |
| `.json`&nbsp;or&nbsp;`.csv` | Every field of each line, its package too, to read in a script or a spreadsheet |
| `.html` | The log as a web page, for someone without the app: the lines as the tab shows them, with a card under each message your fieldbooks read. In the page, **Find** keeps the lines that hold what you type, and **Show** picks which cards show. It opens in a current browser and needs no internet. Up to 1,000,000 lines and 150 MB; past that, nothing is written and a card says so |
| `.dlt` | On a binary DLT log only: the messages' bytes as the file stores them |

The `.json`, `.csv` and `.html` hold the time unless you switch off **Preferences → General →
Include the timestamp column**, which also applies to **Copy as → Markdown table**.

**A `.zip` or `.7z` of filtered or selected lines has more than the lines,** but never the
Summary, even if the filter shows every line. If the tab has them, it has each note that is on at
least one of its lines, with the note's words in full; the observations and device actions from
its first line to its last, even where the filter hides the line they are on; and the package
names of only the processes that wrote its lines. To send it without your notes, observations and
device actions, use [Make a copy to share](#make-a-copy-to-share); the package names stay. For
the lines alone, save a **Log only** `.txt`.

Saving runs in the background; one that takes a while shows a message with **Cancel**, and when
it is saved, the message has **Show in folder**. Closing the tab does not stop a save: it finishes,
and its message moves to the main window. Quitting asks first, such as *An export is still under
way. Quit and stop it?*

<details>
<summary>When Export writes nothing, and saving over an open log</summary>
<p></p>

> Export writes no file, and leaves one already there as it was, if:
>
> - the query has a mistake: the save dialog does not open;
> - you cancel while it waits, or another filter takes over;
> - the filter cannot finish: the status line says why;
> - the log's file changed on disk, or cannot be read any more, since the tab read it: a card names
>   the file, with *Nothing was exported.*;
> - another export is still writing that file: *Another export is still writing that file.*;
> - the tab's own lines come from that file: its file, a file of a recording opened in parts, the
>   `.zip` or `.gz` it was read out of, or a bug report's `.zip`, also under another name. Written
>   over, the file would keep only what the tab holds. A card says *Can't save over f.txt*, then
>   *This tab's lines come from it. Save to another name.* (**Save as…** too);
> - there are no log lines to write: *Nothing to export.* (**Save…** and **Save as…** say *Nothing
>   to save.*) Observations and the app's own rows do not count as lines.
>
> Saving over a log that is open in another tab replaces it, and that tab then opens the new file.
> A tab of that file opened while it is written waits: *cap.zip is being replaced by an export ·
> opens when it's done*. A deleted file's lines saved back to its old name take the notes, Summary
> and observations you change while it runs. Anything you change that the export leaves out is said
> once, such as *the Summary typed during the export isn't in it – an export of some lines takes
> none*.

</details>

---

## Make a copy to share

**File → Make a copy to share…** writes a copy of a `.zip` or `.7z` the app saved, a recording
too, without your own words. It takes the file of the tab you are on, or asks for one, and lists
what the file carries of yours, each with a box: your notes and Summary, your observations, and
your device actions. A ticked box is left out of the copy, and all start ticked.

The copy is written beside it, as `<name> (to share).zip` or `.7z`. Making it does not change the
original; if its tab is in front, your latest notes and observations are saved into the original
first. With nothing of yours to leave out, no copy is made.

Some things always stay in the copy: the log's lines, unmasked, its package names, and, in a file
made with **Export spans**, its spans with their pairs, their patterns and, if they are from a log
file, that file's name. A name can hold a device's serial number or a console's address: see
[Your data](your-data.md#what-a-saved-file-holds).
