# DLT logs

DLT (Diagnostic Log and Trace) is the log of a car's control units, its ECUs. Each message says
which **ECU** sent it, which application on that ECU (its **APID**) and which part of that
application (its **CTID**, the context), and carries a **payload**: the message's text and
values. LogAtelier shows each of these in a column of its own, so you can pick out one
application's warnings as you would an Android tag's. It reads DLT from files: a `.dlt`, or the
text a DLT tool wrote.

<p align="center">
<img src="../images/dlt-main.png" alt="A DLT log from a vehicle ECU in its own columns" width="100%">
</p>

| To | See |
|---|---|
| Open a DLT log and find one application's warnings | [Read a DLT log](#read-a-dlt-log) |
| Know which files open | [What opens](#what-opens) |
| Open a run written as several files | [Several files as one log](#several-files-as-one-log) |
| Know what each column shows | [Columns](#columns) |
| Go to a message number someone gives you | [Line numbers](#line-numbers) |
| Know why a time can be an hour off | [Times](#times) |
| Save as `.dlt`, or copy lines | [Saving and copying](#saving-and-copying) |
| Read a mark such as **‹corrupted›** | [Messages the app cannot fully show](#messages-the-app-cannot-fully-show) |

---

## Read a DLT log

Say a test drive's `trip.dlt` has a navigation fault, and you want the navigation application's
warnings. Here its APID is `NAVI`; yours may have another.

1. Open the file as any log: **File → Open files…** (<kbd>Ctrl+O</kbd>), or drag it onto the
   window. Each message is a row, with its ECU, APID, CTID and payload in columns.
2. In the query bar above the log, type `apid:`. A list offers every application in this log;
   pick `NAVI`. The query now reads `apid:NAVI`, and only that application's messages stay. If a
   line of it is in view, you can instead right-click it → **Filter** → under *Filter by*,
   **APID “NAVI”**; the same menu offers the line's ECU and CTID.
3. Click at the end of the query, type a space and `level:warn`, so it reads `apid:NAVI
   level:warn`. The log changes each time you pause typing. Now only that application's
   warnings, errors and fatal errors stay. Trace and control messages leave too, since they have
   no level.

The query knows DLT's own words: `ecu:`, `apid:`, `ctid:`, `type:`, `subtype:`, `msgid:` and
`payload:`. See [The query language](query-language.md#fields-in-dlt-logs). Other ways to find
lines:

- **Paste a DLT line into the query bar,** on a DLT tab: it becomes a filter for that line's
  APID, CTID and payload.
- **Bring in a DLT viewer's filter file** (`.dlf`) as patterns, on a DLT tab. A filter that
  cannot work the same way comes in switched off, with the reason. See
  [Pack files](patterns-analyze-library.md#pack-files).
- **Find a value your decoders label** with `label:`. See [Decoded values](decoded-values.md).
- **Time something with a span:** in a span pair's card, the **Same PID** box matches the same
  ECU and Session ID, or the ECU alone for messages with no Session ID. See
  [The pair's card](find-search-spans.md#the-pairs-card).

---

## What opens

A DLT log opens without a message, unless damaged bytes were skipped or files opened as one go
back in time. **View → Read as → Auto** names the kind the app found:

| File | **Read&nbsp;as&nbsp;→&nbsp;Auto**&nbsp;shows |
|---|---|
| A binary `.dlt` (DLT version 1), also `.dlt.gz`, or a `.dlt` inside a `.zip` or `.7z`. It is recognised by its content, so one saved as `.log` or `.txt` opens as DLT too | **Auto&nbsp;(DLT&nbsp;file)** |
| A DLT viewer's text export (ASCII or UTF-8) | **Auto&nbsp;(DLT&nbsp;Viewer&nbsp;export)** |
| `dlt-convert -a` text | **Auto&nbsp;(dlt&#8209;convert&nbsp;text)** |
| `dlt-receive -a` text | **Auto&nbsp;(dlt&#8209;receive&nbsp;text)** |

- **A `.dlt` is read where it is,** not converted or copied first, so a large one opens without
  waiting for a copy. One in a `.dlt.gz`, `.zip` or `.7z` is first unpacked to the app's cache.
- **A `.dlt` that a logger is still writing keeps loading,** except in an archive or a
  `.dlt.gz`. Each message shows once all of it is there.
- **Damaged bytes are skipped,** and a message after opening says how many, such as *Opened as
  DLT file · skipped 2 damaged stretches (114 bytes)*. If you open the file while its logger is
  halfway through a message, that message is counted there too.
- **A non-verbose message shows its message ID and its bytes,** since the app does not read an
  ECU's description file: see [Messages the app cannot fully show](#messages-the-app-cannot-fully-show).
- **If the app did not recognise a DLT text export,** choose **View → Read as → DLT**. On a
  `.dlt`, **Read as** offers only **Auto** and **DLT**.

Two kinds of DLT file are not read yet. Their tab has no lines, only a card that says which:
*This is a DLT version 2 file, which isn't read yet*, or *This DLT capture has no stored times,
which isn't read yet*.

---

## Several files as one log

A logger can write one run as several files, such as `App_001.dlt` and `App_002.dlt`. **File →
Open as one tab…** opens them as one log. Pick the `.dlt` or `.dlt.gz` files, or a `.zip` or
`.7z` that holds them. A card shows the files first, in the order they will be read, as for any
archive, and you can change it there: see
[Several files as one log](opening-logs.md#several-files-as-one-log).

- **Which files join by themselves:** files in one folder with the same name and a number, such
  as `App_001.dlt` and `App_002.dlt`. A date and time may follow the number, as in
  `App_001_20261129_100001.dlt`. `Test_001.dlt`, `Test_002.dlt` and so on form a second group.
- **Which do not:** parts of one run named otherwise, such as `trip_morning.dlt` and
  `trip_afternoon.dlt`, join only when you join them on the card. Files in different folders never
  join by themselves, even with the same names: a `.zip` with a folder for each unit shows a group
  for each unit.
- **Two ECUs' logs from the same time are two logs, not one:** joining puts files end to end, not
  side by side. Open each in a tab of its own, and look through both at once with **Edit → Search
  in → This group** or **All tabs**: see [Search several tabs](find-search-spans.md#search-several-tabs).
- **The order:** by name, with numbers counted as numbers, so `car_9` comes before `car_10`.
- **The numbers:** messages are numbered on through the files, as a DLT viewer numbers them. The
  **Selected line** panel names the file a message is in and its index there, counted from 0:
  *dlt_002.dlt, its message 36*.
- **Times that go back:** if a file starts earlier than the one before it ended, the message
  after opening names the first such file, such as *times go back at file 2 of 3*.

Only binary `.dlt` files join a set of them. If you pick a file of another kind, the card says
which one cannot join. To open each file in a tab of its own instead, use **File → Open files…**.

---

## Columns

| Column | Shows |
|---|---|
| **Time** | In a `.dlt`, when the message was stored; in a text form, the time its tool wrote. See [Times](#times) |
| **ECU&nbsp;time** | Seconds since the ECU started (DLT's timestamp) |
| **ECU** | The ECU ID |
| **APID** | The application ID |
| **CTID** | The context ID |
| **Type** | The message type: `log`, `app_trace`, `nw_trace` or `control`. Empty if the message does not say, or its type is not one of these |
| **Subtype** | A log message's level (`warn`, `info`), or a trace or control message's subtype |
| **Payload** | The message |

More columns are hidden by default; switch them on from **View → Columns**: **Mode** (verbose or
non-verbose), **Counter** (the message counter), **Session** (the session ID), **Args** (how
many values), **Index** (the message's number in a DLT viewer) and **Delta** (the time since the
line above). When there is little room, the Time column drops its date, then **ECU time** is
hidden.

A log message's **Subtype** is in its level's color, such as `warn` in warn's. A trace or control
message has no level, so its **Subtype** is plain.

With **Preferences → Appearance → Row colors** set to **Whole row**, the whole row takes the
color instead: a log message's row its level's color, and a trace or control message's row
info's color.

`level:verbose`, or `level:verbose-fatal`, also shows trace and control messages, though they
have no level. Add `type:log` for log messages only.

---

## Line numbers

Each line's number is its message's index, counted from 0, as a DLT viewer shows it. So a
message number someone gives you for the same file works with **Go → Go to line…**
(<kbd>Ctrl+G</kbd>).

- **A text export of only some messages,** such as a filtered one, keeps each message's own
  number, so the numbers jump where messages were left out. **Go to line…** with a number that
  was left out says *Line 42 isn't in this file.* and stays where it was.
- **A message too long for one row** takes several, and only its first row has the number. In
  `dlt-convert` text, a line where two messages were printed together has no number.
- **`dlt-receive` text** has no index, so its lines are numbered as the file's lines, from 1.

---

## Times

In a binary `.dlt`, the Time column shows each message's stored time in your PC's time zone. It
uses one offset from UTC for the whole file: the one your time zone has on the date the file was
last written (for a file in an archive, the date the archive gives it; for files opened as one,
the last file's). So in a file written after a daylight-saving change, the messages stored
before it show an hour off. **ECU time** is never moved.

A DLT viewer's text export, and `dlt-convert` or `dlt-receive` text, show their times as written.

---

## Saving and copying

On a binary `.dlt` tab, **File → Save as…**, **File → Export filtered lines…** and **Edit →
Export selected lines…** also offer **DLT files (\*.dlt)**, and so does **File → Save…** when it
is available. That file holds the messages' bytes as the original stores them. A tab read from a
text form does not offer it; the other file types are there: see
[Save, Save as and Export](bookmarks-notes-sharing.md#save-save-as-and-export).

Two **Copy as** choices are greyed on a DLT tab, each with its reason: **Line as threadtime**
(*DLT lines have no logcat form*) and **Line with package** (*DLT lines have no package*).

---

## Messages the app cannot fully show

This is for a binary `.dlt`; a text form shows what its tool wrote.

- **A non-verbose message,** other than a control message, shows its message ID, then its first
  256 bytes as text and as hex. The app does not read an ECU's description file.
- **A value that cannot be shown** has a mark beside the text. Point at the mark, or open the
  **Selected line** panel, for the reason, such as *Value 2 of 2 is missing: the message ends
  before it.*

  | Mark | Means |
  |---|---|
  | **‹corrupted›** | The message is wrong. For example, it counts more values than it holds, ends too early, or has a type DLT does not have |
  | **‹not&nbsp;shown›** | A value the app does not print yet, such as an array, a struct or a fixed-point number. The values after one of these three are not shown either |

  **Copy as → Line as written**, **Save**, **Save as** and **Export** leave the mark out, since
  it is not part of the message. <kbd>Ctrl+C</kbd> copies the line as the log shows it, mark
  included.
