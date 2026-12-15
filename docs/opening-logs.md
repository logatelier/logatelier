# Opening logs

This page shows every way to open a log, what LogAtelier can read, and what happens when a log
changes while it is open.

| To | See |
|---|---|
| Open a log, or several | [Open a file](#open-a-file) |
| Check what LogAtelier can read | [What opens](#what-opens) |
| Open logs from a `.zip` or `.7z` | [Archives](#archives) |
| Read several files as one log | [Several files as one log](#several-files-as-one-log) |
| Open an Android bug report | [Bug reports](#bug-reports) |
| Know what happens when a file changes | [Files that change](#files-that-change) |

---

## Open a file

| To | Do |
|---|---|
| Open&nbsp;one&nbsp;or&nbsp;more&nbsp;logs | Press <kbd>Ctrl+O</kbd> and choose them, or drag them onto the LogAtelier window |
| Open a log you opened before | Choose **File → Open recent**. It lists the last ten |
| Open&nbsp;a&nbsp;log&nbsp;from&nbsp;Explorer | Right-click it and choose **Open with → LogAtelier** (first switch this on in LogAtelier: **File → Preferences… → General → Offer this app in Explorer's “Open with”**) |
| Read several files as one log | Choose **File → Open as one tab…**. See [Several files as one log](#several-files-as-one-log) |

Each file opens in a tab of its own. You can open up to 50 at once. With more, LogAtelier says so
and opens none, so open them in smaller groups.

- **The <kbd>Ctrl+O</kbd> window** lists every file, so a rotated log such as `logcat.1`, or one
  with no extension, shows too. To list only logs and archives, choose **Logs and archives** as the
  file type.
- **Explorer** lists LogAtelier under **Open with** for `.log`, `.txt` and `.dlt` files. For a log
  with another extension, or none, use **Choose another app** in that menu, and pick
  `LogAtelier.exe`.
- **A log that is already open** is not opened twice: its tab comes to the front. To see the same
  log twice, such as with two filters, right-click its tab and choose **New view**.
- **Dragging files** onto a device tab's **Files** list pushes them to the device instead, after
  a card asks you first. While you drag, the window says what the drop will do.

---

## What opens

LogAtelier looks at a file's first lines, not its name, to tell what kind of log it is. So a log
opens with any extension, such as `.out` or `.trace`, or with none at all.

| Log | What LogAtelier reads |
|---|---|
| **Android&nbsp;logcat** | What `adb logcat` writes: its default format, also with options such as `-v year` or `-v usec`, and the `time`, `brief`, `process`, `tag`, `thread` and `long` formats |
| **Android&nbsp;Studio** | Lines copied from Android Studio's Logcat window, and its `.logcat` export |
| **Kernel** | A saved `dmesg`, or a read of `/dev/kmsg` |
| **QNX** | What `slog2info` writes |
| **DLT** | A binary `.dlt` file, and the text that a DLT viewer exports, or that `dlt-convert -a` and `dlt-receive -a` write. See [DLT logs](dlt-logs.md) |
| **A&nbsp;serial&nbsp;console&nbsp;log** | A console's log that LogAtelier saved |
| **Any other text** | Plain lines, with line numbers, that you can filter and search |

In an Android, kernel, QNX or DLT log, each line's parts, such as its time, level and tag, are in
columns of their own, so you can filter by them. [Columns](reading-the-log.md#columns) lists
them.

After a log opens, a short message says how LogAtelier read it, such as *Opened as logcat -v
brief*. A log in `adb logcat`'s default format, with no options, or a DLT log, shows no message.

### If a log was read the wrong way

Choose **View → Read as**, then the kind of log:

**Auto** · **Logcat** · **Android Studio** · **Kernel (dmesg)** · **QNX slog2info** · **DLT** ·
**Plain text**

**Auto** goes back to what LogAtelier found. **Plain text** also shows the lines that a format
hides, such as the `[ header ]` lines of `-v long`. A binary `.dlt` file is always read as DLT.

Whichever you choose, the tab keeps its filter, patterns, bookmarks and place.

---

## Archives

| You open | LogAtelier |
|---|---|
| A `.zip` or `.7z` that LogAtelier saved | Opens the log in it, with the notes saved in it |
| An Android bug report's `.zip` | Opens it as a group of tabs. See [Bug reports](#bug-reports) |
| Another `.zip` or `.7z` with one file | Opens that file |
| Another `.zip` or `.7z` with several files | Lists them, so that you can choose which to open. See [Choose files from an archive](#choose-files-from-an-archive) |
| A `.gz` file, such as a rotated `messages.1.gz` | Opens the file in it |
| A `.tar.gz` file | Does not open it yet, and says so |

LogAtelier unpacks an archive's logs once and keeps them, so the archive opens faster the next
time. In **File → Preferences… → Memory & storage**, the **Unpacked bundles** row shows how much
space they take. There you can also change its limit (4 GB by default) or clear them. A bug report
is not kept: it is unpacked each time you open it.

### Choose files from an archive

When an archive holds several files, LogAtelier lists them, with the logs already ticked.

1. Tick the files you want, and untick the others.
2. Select **Open** (the button says how many, such as **Open 3 files**).

The files open in a tab group named after the archive. **Open** takes up to 50 tabs at once, and
files joined in one tab count as one. With more ticked, the button is greyed and the list says so.

- **To find a file** in a long list, type part of its name in **Filter files** (<kbd>Ctrl+F</kbd>).
- **To tick many files at once,** select their rows with <kbd>Ctrl</kbd>+click,
  <kbd>Shift</kbd>+click or <kbd>Ctrl+A</kbd>, then press <kbd>Space</kbd>.
- **A `.zip` or `.7z` inside the archive** is a row that opens out: click its arrow.
- **A file that is already open** is marked *open*. If you untick it, its tab closes when you
  select the button, which then says **Close 1 tab** (or **Open**, when you open other files
  too).
- **To open more files later,** right-click a tab from the archive and choose **Open more from
  …**, with the archive's name.

To read several of the files as one log, select them and choose **Join selected in one tab**,
at the bottom left. The next section says how they are joined.

---

## Several files as one log

Some logs are kept as several files, one after another:

- Android's own log on the device: `logcat`, `logcat.001`, `logcat.002`, …
- A Linux device's rotated logs: `messages`, `messages.1`, `messages.2.gz`, …
- A DLT logger's files: `App_001.dlt`, `App_002.dlt`, …

To read them as one log, choose **File → Open as one tab…**, then choose the files, or the
`.zip` or `.7z` that holds them. LogAtelier first lists them, already joined, oldest first, so you
can check the order before anything opens.

Files with other names, such as `car_9.log` and `car_10.log`, are not joined by themselves. To
join them, select them in the list and choose **Join selected in one tab**. They go in name order,
with numbers counted as numbers, so `car_9` comes before `car_10`.

To change the order, drag a file, or press <kbd>Alt+Shift+↑</kbd> or <kbd>Alt+Shift+↓</kbd>.
<kbd>Del</kbd> takes a file out of the group: it then opens in a tab of its own, unless you
untick it. **Split** gives each file its own tab again. Then select **Open**.

The files must be the same kind of log, written the same way. If they are not, LogAtelier says
which two files differ, and does not join them.

In the joined tab:

- The line numbers continue from one file to the next: if the first file has 1,000 lines, the
  second file starts at 1,001. A band at the start of each file shows its name, and
  where it is, such as *file 2 of 4*. While you scroll through a file, its band stays at the top.
  Click it to go back to the file's start.
- The **Selected line** panel names the file a line comes from, and its line there: *Line 4,812
  · logcat.002, its line 37*.
- If a file starts earlier than the file before it, the files are probably in the wrong order.
  The message that says how the log was read then names that file, such as *Opened as logcat
  -v usec · times go back at file 2 of 3*. To fix the order, choose the files again and move that
  one, as above.
- Your bookmarks, notes and observations are kept with each file. So they are there when you
  open the file alone, and when you join it with others in any order.

---

## Bug reports

From a device you have connected, take one with **Take bug report** on its device tab: the app
copies it to this PC and opens it (see [Take a bug report](device-tab.md#take-a-bug-report)).
Open the `.zip` from `adb bugreport`, or one someone sent you, like any file. It opens as a group
of tabs:

| Tab | Holds |
|---|---|
| **Device Info** | A short summary: the build, how long the device had been up, the battery, the CPU load, the memory, and the busiest processes |
| **Main Log** | The system and main logs |
| **Event Log** | The event log |
| **Kernel Log**, often with **(logcat)** or **(dmesg)** after it | The kernel log. The word in brackets says how the report collected it |
| **Other&nbsp;Sections&nbsp;(dumpsys,&nbsp;etc.)** | Everything else in the report, such as the service and thread dumps, as the report has it. Each section's heading is bookmarked, so <kbd>F2</kbd> goes to the next section |

If the report has no event log, for example, there is no **Event Log** tab. A report whose layout
LogAtelier does not recognise opens whole, in one tab named **Full Bug Report**. Each tab reads its
part the first time you select it.

---

## Files that change

A log can change while it is open, when another program writes, replaces or deletes it:

| When the file is | LogAtelier |
|---|---|
| Still being written, such as by `adb logcat > log.txt` | Keeps reading it. New lines show within about a second. If you are at the end of the log, it follows them. If you scrolled up, a count of the new lines shows at the foot of the log: click it, or press <kbd>Ctrl+End</kbd>, to go to the newest line |
| Rewritten or replaced | Reads it again, in the same tab. The filter, the patterns, and the notes whose lines are still in the file stay. The bookmarks and your place in the log are lost, because the lines changed. If you are writing a note or a dialog is open, LogAtelier waits until you are done |
| Deleted or renamed | Keeps its lines in the tab, under a banner that says the file was deleted |
| Missing when its tab loads, such as after a restart | Shows *Couldn't open* and the file's name over an empty tab. Opens the file by itself as soon as it is back |

> [!IMPORTANT]
> When a file is deleted or renamed, its lines are only in its tab. To keep them, select
> **Save…** in the banner before you close the tab or LogAtelier.

**A log on a network share needs the share to answer.** In this version, if the share stops
answering, such as when you leave the network, the window stops responding until the share
answers again or Windows gives up on it. Nothing is lost: the tab then says the file *can't be
read any more*, and works again once you are back on the network. Before you leave the network,
close those tabs, or copy the logs to this PC.

A log inside a `.zip` or `.7z` is not followed as it grows, as a plain file is. If the archive
itself changes on disk, the tab opens the log again from it.

A `.zip` that LogAtelier saved holds your notes inside it. If another program puts a different
archive in its place, LogAtelier stops writing into it: the tab keeps what it shows, and a banner
says that the notes you write from then on are not saved. When you close the tab, LogAtelier asks
what to do with them.

---

## Large files

A large file shows as soon as LogAtelier has found where its lines start, and you can search its
text from then. While LogAtelier reads the rest, the status line says **indexing…**. A filter on a
field, such as `tag:` or `time:`, waits until then under an **Indexing…** banner, and runs by
itself.

A file of up to 10 million lines always opens whole. For a longer file, how many lines a tab can
show depends on the free RAM: over 25 million with 8 GB free. If the file has more than that, the
tab shows only its newest lines, and says so: *Showing the newest … lines: all … need more memory
than is free*.

In Windows PowerShell 5.1, `adb logcat > log.txt` saves the log as UTF-16. LogAtelier opens such
a file as it is, so you do not need to convert it.
