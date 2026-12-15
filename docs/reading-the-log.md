# Reading the log

This page explains what the log shows besides the lines themselves, and how to make it easier to
read.

| To | See |
|---|---|
| Show, hide or move columns | [Columns](#columns) |
| Go to a line by its number | [Line numbers](#line-numbers) |
| See every detail of a line | [The Selected line panel](#the-selected-line-panel) |
| Open a run of repeated lines | [Repeated lines](#repeated-lines) |
| Know what the lines across the log mean | [Divider lines](#divider-lines) |
| Find crashes | [Crashes](#crashes) |
| Know which app wrote a line | [Package names](#package-names) |
| Read a log whose device clock jumped | [A device clock that jumps](#a-device-clock-that-jumps) |
| Show a name beside a code or a value | [Decoded values](decoded-values.md), a page of its own |
| Read SELinux denials | [SELinux denials](#selinux-denials) |
| Change the theme or the text size | [Themes and text size](#themes-and-text-size) |

---

## Columns

LogAtelier has three sets of columns. Kernel and QNX logs and serial consoles use the Android
columns:

| Android | DLT | Plain&nbsp;text |
|---|---|---|
| Time, PID-TID, Lvl (the level), Package, Tag, Message | Time, ECU time, ECU, APID, CTID, Type, Subtype, Payload | Text |

| To | Do |
|---|---|
| Show or hide a column | Choose **View → Columns**. This changes every tab of the same kind of log |
| Move a column | Drag its title. **View → Columns → Reset column order** puts them back |
| Change a column's width | Drag the edge of its title |
| See the time since the line shown above | Turn on **View → Columns → Delta** |
| Keep the first column in view while you scroll sideways | Turn on **View → Columns → Sticky first column** |
| See long messages without scrolling sideways | Turn on **Preferences → Appearance → Wrap long lines**. Every row is then three lines high, and a longer message is cut after its third line. The **Selected line** panel shows it whole |

A log without package names has no **Package** column. In a narrow window, LogAtelier leaves out
the date first, then **PID-TID** (**ECU time** in a DLT log).

---

## Line numbers

In a file's tab, a line's number is its line in the file, even while a filter hides other lines. So a number that
someone gives you for the same file finds the same line: choose **Go → Go to line…**
(<kbd>Ctrl+G</kbd>).

- In a log made of several files, the numbers continue from one file to the next: if the first
  file has 1,000 lines, the second file starts at 1,001. The **Selected line** panel also gives a
  line's number in its own file.
- Lines that a format hides, such as the `[ header ]` lines of `-v long`, are not shown, so their
  numbers are skipped.
- A Live tab numbers its lines from 1, and from 1 again after you clear it.
- A DLT log uses its messages' own numbers, if it has them. See
  [Line numbers](dlt-logs.md#line-numbers) on the DLT page.

Line numbers are on by default. To turn them off or on, choose **View → Columns → Line numbers**. A plain text log always
shows them.

**In a text log, a line longer than 64 KB is cut into several rows, each with its own number.**
This keeps one huge line, such as in a binary file, from slowing the window or using up its
memory. Log lines are far shorter: an Android log line is about 4 KB at most. If a log does have
such a line, the numbers after it are higher than in the file. Only the first row has the line's
time, level and tag, so a filter on a field, such as `level:info` or `tag:`, shows the first row
and hides the rest of the line.

---

## The Selected line panel

To see every detail of a line, select it and choose **View → Selected line panel**
(<kbd>Ctrl+Shift+D</kbd>). The panel is at the right of the window, when the window is wide
enough. It shows:

- each field of the line, with a button to copy it. The tag, package and PID-TID (in a DLT log,
  the ECU, APID and CTID) also have a button to filter by it. PID-TID's filters by that thread.
- the whole message. A message that is only JSON or XML is laid out to be readable, so it can
  differ from how it was written.
- the values that your decoders read from the line, in a **Fieldbook** section. See
  [Decoded values](decoded-values.md).
- for a line of a crash or a Java stack trace, all the lines of it. Each `at …` line is a link to
  that line in the log.

While a filter hides the line, the panel says **Hidden by the filter.**

---

## Repeated lines

When the same line comes several times in a row, LogAtelier folds the run into one row with a
count, such as `×48`. So a line logged every second does not fill the screen. Lines are the same
when they have the same level and message, and come from the same writer: on Android the same
process and tag, in a DLT log the same ECU, APID and CTID.

| To | Do |
|---|---|
| Open or fold a run | Press <kbd>Enter</kbd> or <kbd>Space</kbd> on it, or click its arrow beside the line number |
| See every repeat, always | Switch off **Preferences → Appearance → Collapse duplicate lines** |

A run folds only lines that come one right after another, so a fold never hides a line that is
not a repeat.

---

## Divider lines

A divider is a line across the log that marks a moment, such as logcat's
`--------- beginning of main` or LogAtelier's own **device rebooted**. Dividers stay in view under
any filter. They are not counted as matching lines, and Search
does not list them. The **Analyze** list shows LogAtelier's own ones, such as **device rebooted**,
in their places between its results, with your observations, so you can see what happened between
two hits. Analyze's count of lines leaves them out.

---

## Crashes

In Android, kernel and QNX logs, and serial consoles, LogAtelier marks the lines of a crash as it
reads them.

**A Java crash or an ANR:**

- the line that starts it: a message that starts with `FATAL EXCEPTION` or `ANR in …`
- up to two more lines with the same tag, right after it
- the Java stack trace that comes next: the `at …`, `Caused by:` and `… more` lines

If a line from anything else comes in between, as in a busy log, the crash ends there. The Java
lines after it are then marked as a stack trace, but not as part of the crash.

**A native crash:**

- the crashing process's last line, such as `Fatal signal 6 (SIGABRT)`, from `libc`
- the whole report Android writes after it, from the `*** *** ***` line on: the signal, the
  registers and the backtrace (`#00 pc …`). Lines from other processes in between are not marked.

| Type | To see |
|---|---|
| `is:crash` | The lines marked as part of a crash |
| `is:stacktrace` | Those, and every other Java or native stack trace line (`at …`, `#00 pc …`) |
| `-is:crash` | Every line but the marked crash lines |

Type these in the query bar. [The query language](query-language.md) lists everything you can
type there. To list the crashes without hiding the rest of the log, type `is:crash` on the
**Search** page instead (<kbd>Ctrl+Shift+F</kbd>): double-click a row to see that crash among the
lines around it.

To go to the next warning, error or crash line, press <kbd>F8</kbd>; for the one before it,
<kbd>Shift+F8</kbd>. It stops at the ends of the log: past the last one, the status line says
*No warning, error or crash line after this one*.

DLT logs and plain text are not searched for crashes.

---

## Package names

On Android, a line's **Package** is the app or process that wrote it.

- **In a live capture,** LogAtelier reads the device's list of processes about once a second.
  Lines keep the right name even when Android gives a process number to another process later, or
  the device restarts.
- **A log file from `adb logcat`** has no package names. A `.zip` or `.7z` that LogAtelier saves
  keeps them inside. For a `.txt` saved with
  [Log only](bookmarks-notes-sharing.md#save-save-as-and-export), LogAtelier keeps them on this PC.
- **Lines from Android Studio**, copied from its Logcat window or saved as a `.logcat` file,
  already name the app on each line, and LogAtelier shows that name as the package.

Some lines have no package, such as those of a process that started and ended within a second.
A process that had already ended when the capture started is named from the line that says it
died, on Android 12 and later. Rarely, a line written up to 2 seconds before a process started
shows that process's name. It happens only when its process number belonged to another process
just before.

A `package:` filter leaves out the lines with no package. The status line says how many, such as
**1,204 lines with no package**, with **Add to filter**. It adds `-has:package` beside each
package the filter names, such as `package:com.example.app | -has:package`, so those lines show
too. Their **Package** stays blank.

---

## A device clock that jumps

A device without a clock battery can start on a default date, jump when the network sets its
clock, and go back when it restarts. The **Time** column always shows the times in the log, and
`time:` goes by them.

For **Delta**, the pattern charts, `age:` and spans, LogAtelier works out one timeline without the
jumps:

| When the clock | LogAtelier reads it as |
|---|---|
| Steps forward by less than a day | Time passing, even if the clock was set |
| Steps back by up to 5 minutes | Lines slightly out of order |
| Jumps away for up to 8 lines, and comes straight back | Stray lines: each takes the time of the line before it |
| Goes from December to January, less than a day later | The new year |
| Jumps in any other way, when it was set or the device restarted | A jump. In a file, LogAtelier counts no time across it. In a live capture, it counts the time between the two lines' arrival at this PC |

In a live capture, `age:` goes by when each line reached this PC.

To see what the clock did, point at the bar of a pattern's chart where it jumped. To mark each
jump with a dotted line across the pattern charts, turn on **Preferences → Appearance → Lines at
time jumps**. The log then also shows a thin line where the date changes.

---

## SELinux denials

To see a log's SELinux denials, choose **View → Dock pages → SELinux**. It lists one row for each
source, target and class, in the order they were first denied. Numbered app domains, such as
`untrusted_app_34` and `untrusted_app_35`, share a row. Each row says how many denials
there were, whether they were enforcing or permissive, and which apps or processes they came from.

Select a row for its whole denial, and advice on what to do. For some denials, the advice has
policy lines to start from, in the style of Android's own policy (Android 13 to 17), and the file
each goes in. **Copy** copies them. Where the denial does not give a name, the lines have
`<name>` in its place: fill it in before you use them. Press <kbd>Enter</kbd> on a row, or double-click it, to go to
its first line in the log.

**The advice comes from the denial and the Android release, not from your device's policy, so
check it before you use it.**

> [!WARNING]
> **Show plain allow** and **Copy the plain allow** give the bare `allow` rule, as `audit2allow`
> writes it, even when the advice says that the access is not allowed. **It is not the fix:** it
> can allow what Android forbids. What you copy does not include this warning.

---

## Themes and text size

| To change | Choose |
|---|---|
| The theme: **Dark**, **Dim**, **Night**, **Dusk**, **Midnight**, **Light**, **Paper**, **Mist**, or **System** to follow Windows | **View → Theme**, or **Preferences → Appearance** |
| The size of the log's text | **View → Zoom in** <kbd>Ctrl++</kbd>, **Zoom out** <kbd>Ctrl+-</kbd>, **Reset zoom** <kbd>Ctrl+0</kbd> |
| The height of the rows | **Preferences → Appearance → Row density** |
| The colors of the levels | **Preferences → Appearance → Row colors** and **Level colors** |
| The same color for each tag, everywhere | **Preferences → Appearance → Color tags consistently** |

When a Windows contrast theme is on, LogAtelier uses its colors.

To turn off LogAtelier's animations, switch on **Preferences → Appearance → Reduce motion**. When
Windows' **Animation effects** is off, they are off anyway. Either way, what shows that the app is
still working keeps moving, such as the rows that move while a large file loads, so the app never
looks stuck.
