# The query language

A query picks which lines a log shows. You type it in the query bar above the log, and the log
keeps only the lines that match. The same queries work on the Search page, which lists matching
lines without hiding the others ([Find, Search and Spans](find-search-spans.md)), and in
patterns, which color and count the lines they find
([Patterns, Analyze and the Library](patterns-analyze-library.md)).

A query is made of three kinds of parts:

- **Text**, such as `connection lost`, finds lines that hold it, spaces included.
- **Fields**, such as `tag:WindowManager` or `level:error`, look at one part of the line only.
- **And, or, not** combine them: `&` for *and*, `|` for *or*, `-` for *not*. A space next to a
  field also means *and*: `timeout level:warn`. The same field twice is the exception:
  `tag:A tag:B` means either tag, since a line has only one ([more](#combining-terms)).

| To | See |
|---|---|
| Try a first query | [Your first query](#your-first-query) |
| Find a ready query for a common case | [Common queries](#common-queries) |
| Look up what you can type | [Text](#text) · [Combining terms](#combining-terms) · [Android fields](#fields-in-android-logs) · [DLT fields](#fields-in-dlt-logs) · [Plain text](#plain-text-files) |
| Get help while you type, or when nothing matches | [Help while typing](#help-while-typing) · [If nothing matches](#if-nothing-matches) |
| Filter without typing, from a line | [Filtering from a line](#filtering-from-a-line) |
| Match by time, or lines that look alike | [Time](#time) · [Lines like this one](#lines-like-this-one) |
| Use your patterns, spans or notes in a query | [Patterns, spans and notes](#patterns-spans-and-notes) |
| Use regular expressions, or match upper and lower case | [Regular expressions](#regular-expressions) · [Upper and lower case](#upper-and-lower-case) |
| Keep a query to use again | [Saved and recent queries](#saved-and-recent-queries) |

---

## Your first query

Say the Wi-Fi keeps dropping on a device, and you want to see why.

1. Press <kbd>Ctrl+K</kbd>, or click the query bar above the log.
2. Type `wifi`. The log keeps the lines that have "wifi" in their message, tag or package, in
   upper or lower case, also inside longer words such as *WifiService*.
3. Type a space and `level:warn`, so the query reads `wifi level:warn`. Now only the warnings,
   errors and fatal errors among them stay.
4. If one talkative tag fills the view, leave it out: `wifi level:warn -tag:chatty`.
5. To see every line again, delete the query, or select the query bar's **Clear** button (**×**).

The log changes each time you pause typing. As you type, a list offers field names and values,
such as the log's tags, and <kbd>F1</kbd> shows every field you can use: see
[Help while typing](#help-while-typing).

A query hides the lines that do not match. To look for text without hiding any lines, use Find
(<kbd>Ctrl+F</kbd>) or Search: see [Find, Search and Spans](find-search-spans.md).

---

## Common queries

| To show | In an Android log | In a DLT log |
|---|---|---|
| Errors, fatal errors included | `level:error` | `level:error` |
| Warnings only, not errors | `level:warn-warn` | `level:warn-warn` |
| One source's lines | `package:com.example.app` | `apid:NAVI` |
| Without the noise | `-tag:chatty` | `-type:control` |
| A phrase, as written | `connection lost` | `connection lost` |
| Two words, in any order | `connect & timeout` | `connect & timeout` |
| The last five minutes | `age:5m` | `age:5m` |
| Crashes | `is:crash` | Not in DLT logs |

In a plain text file, text, `&`, `|` and `-` work the same; it has no fields.

---

## Text

- **Words typed together are one phrase,** found as typed, in upper or lower case, also inside a
  longer word: `connect fail` finds "Connect failed".
- The text is looked for in the **message, the tag and the package**, but not across them: a
  phrase that starts in the tag and continues into the message finds nothing. In a DLT log, in the payload, the
  ECU, the application and the context.
- **A time or a date typed without other words,** such as `07:41` or `09-08` (8 September), also
  finds the lines printed then. See [Time](#time).
- `message:timeout` looks in the message only (`payload:` in a DLT log).
- **Quotes** keep text as typed: `"(adj 900)"` finds that text, brackets included. Inside quotes,
  `( ) | & -` and field names are plain text.
- Text is also looked for in a **column you hid**: Tag or Package, or in a DLT log ECU, APID or
  CTID. When some lines match only there, the status line at the bottom of the window says so,
  such as **50 only in hidden Package**, with **Show column** to bring the column back.

---

## Combining terms

Each part of a query, such as `wifi` or `level:warn`, is a term.

| Write | Meaning |
|---|---|
| `a & b` | **And:** both, each anywhere. `connect & timeout` also finds `connectTimeout=5000` |
| `a \| b` | **Or:** either |
| `-a` | **Not:** leave these lines out. `-tag:chatty`, `-"connection lost"` |
| `( … )` | Group: `(tag:A \| tag:B) & pid:1234` |
| `tag:A pid:1234` | **And**, the same as `tag:A & pid:1234` |
| `tag:A,B` or `tag:A tag:B` | **Or:** either tag |
| `-tag:A -tag:B` | Neither tag |

Between plain words, a space is part of the phrase. Next to a field, quoted text or a bracket, a
space means *and*.

The same field twice means *or* for `tag:`, `pid:` and `package:`, and in a DLT log for `ecu:`,
`apid:`, `ctid:`, `type:`, `subtype:` and `msgid:`, since a line has only one of each. Other
fields twice, such as `level:` or `label:`, mean *and*.

Put quotes around a value with a space, a comma, or one of `(`, `)`, `|` and `&` in it:
`tag:"My Tag"`.

---

## Fields in Android logs

| Field | Example | Shows |
|---|---|---|
| `tag:` | `tag:ActivityManager` | That tag, exactly |
| `level:` | `level:warn` | That level and above |
| `level:`&nbsp;(range) | `level:debug-info` | From one level to the other, both included. `level:warn-warn` is warnings only |
| `pid:` | `pid:1842` | That process, all its threads. `pid:1842-1901` is one of its threads, as the PID-TID column shows it |
| `package:` | `package:com.example.app` | Lines from the process with exactly that name. An app's other processes have names of their own, such as `com.example.app:remote` |
| `has:package` | `-has:package` | `has:package`: lines whose process name is known. `-has:package`: lines with no process name. To keep these in a `package:` filter, select **Add to filter** in the status line. See [Package names](reading-the-log.md#package-names) |
| `message:` | `message:timeout` | That text in the message only |
| `is:crash` | `is:crash` | Crash lines: a `FATAL EXCEPTION` or an ANR with the Java stack lines after it, or a native crash whole, its backtrace included. See [Crashes](reading-the-log.md#crashes) |
| `is:stacktrace` | `is:stacktrace` | The crash lines, and stack frames (`at …`, `#00 pc …`) found elsewhere |
| `label:` | `label:TTS` | Lines where a decoder shows the label *TTS* after a value. See [Decoded values](decoded-values.md) |

Levels are `verbose`, `debug`, `info`, `warn`, `error` and `fatal`, in any case. Letters, such as
`level:E`, do not work.

---

## Fields in DLT logs

| Field | Example | Shows |
|---|---|---|
| `ecu:` | `ecu:IVI1` | That ECU |
| `apid:` | `apid:NAVI` | That application |
| `ctid:` | `ctid:GPS` | That context |
| `type:` | `type:control` | That message type: `log`, `app_trace`, `nw_trace` or `control` |
| `subtype:` | `subtype:func_in` | That subtype, as the Subtype column shows it |
| `msgid:` | `msgid:10001` | A non-verbose message by its ID, or a control message by its service number. Also a range (`msgid:10001-10099`) or a list (`msgid:1,3842`) |
| `level:` | `level:warn` | That level and above, as in Android logs; a range works too |
| `payload:` | `payload:timeout` | That text in the payload only |
| `label:` | `label:RECOVERING` | Lines where a decoder shows the label *RECOVERING* after a value |

- IDs are compared whole: `apid:NAV` does not find `NAVI`. To match the start of an ID, use a
  [regular expression](#regular-expressions): `apid~:^NAV`.
- `-type:control` hides every control message, such as the DLT daemon's.
- A log message's subtype is its level: `subtype:warn` finds warnings only, while `level:warn`
  finds warnings, errors and fatal errors.

Each tab understands the fields of its own kind of log. Typing `tag:Foo` on a DLT tab says
*'tag:' isn't a DLT word – try ctid: or apid:* under the query bar. When Search looks in several
tabs at once, it understands every kind's fields.

---

## Plain text files

A tab that holds a plain text file has no fields: a query matches the text of the whole line.
Text, quotes, `&`, `|`, `-`, brackets, `~:` and `pattern:` work as above, and `has:note` finds
lines with a note.

---

## Help while typing

- **Suggestions:** as you type, a list offers field names and, after some of them, values: the
  log's tags and packages, a process's threads after `pid:1842-`, a DLT log's ECUs, applications,
  contexts, types and subtypes, the levels, your patterns, labels and spans. Values that begin with what you typed come first:
  `tag:activity` lists `ActivityManager` and `ActivityTaskManager`, then `CarActivityService`. <kbd>Esc</kbd>
  closes the list; <kbd>Ctrl+Space</kbd> opens it again. (Not on plain text tabs.)
- **Reference:** <kbd>F1</kbd>, or **Help → Query language**, opens a table of the fields of the
  tab in front, with examples. Clicking an example adds it to the query.
- **Mistakes** are explained in a line under the query bar once you pause or press
  <kbd>Enter</kbd>, such as *'pid:' needs a value*.

<p align="center">
<img src="../images/query-full.png" alt="The query language reference, opened with F1 under the query bar" width="100%">
</p>

---

## If nothing matches

- **Is Aa on?** Then upper and lower case must match exactly. See [Upper and lower case](#upper-and-lower-case).
- **`tag:` and the ID fields match the whole value.** `tag:Activity` does not find *ActivityManager*.
  Use text (`Activity`) or a [regular expression](#regular-expressions) (`tag~:^Activity`).
- **Did you type a time with other words?** `07:41 crash` is one phrase, looked for in the
  text only. To find the lines printed at 07:41 that hold *crash*, write [`time:`](#time) before
  the time: `time:07:41 crash`.
- **Is the text in a column you hid?** The status line says so, with **Show column**.
- **Is it the right kind of tab?** A DLT tab has no `tag:`; the line under the query bar says so.

---

## Filtering from a line

You do not have to type to narrow the log to what a line shows. Right-click the line and point at
**Filter**. It lists the line's values twice, under **Filter by** and under **Exclude**:

- Words you selected in the line's message, if any.
- In an Android log: its tag, package, PID and thread, such as **Tag “WindowManager”**,
  **PID 1842** or **Thread 1842-1901**.
- In a DLT log: its ECU, application and context, such as **APID “NAVI”**.

Pointing at an item shows the term it adds. **Filter by** shows only lines with that value, in
place of any other term on the same field. **Exclude** hides lines with that value and keeps the
rest of the query:

| Query before | You choose | Query after |
|---|---|---|
| `level:warn tag:WindowManager` | Filter by **Tag “ActivityManager”** | `level:warn tag:ActivityManager` |
| `level:warn` | Exclude **Tag “chatty”** | `level:warn -tag:chatty` |

**To see what happened around a line,** right-click it → **Show seconds around** → **±5 s**,
**±10 s**, **±30 s** or **±1 min**. It writes a `time:` term from the line's own time, in place of
any `time:` already in the query, and keeps the rest of the query. So to see every line of that
moment, such as around a crash you found with `is:crash`, clear the query first. A line with no
time of its own, as in a plain text file, does not offer it.

To undo it, press <kbd>Ctrl+Z</kbd> in the query bar, as for anything you typed.

---

## Time

**Around a line you are looking at,** you do not need to type a time: right-click the line →
**Show seconds around** (see [Filtering from a line](#filtering-from-a-line)). To type one:

| To show | Type |
|---|---|
| Lines from 07:35 to 07:45 | `time:07:35-07:45` |
| The same, on 8 September only | `time:09-08 07:35-07:45` |
| One minute | `time:07:41` |
| A whole day, 8 September | `time:09-08` |
| Across midnight, 7 to 8 September | `time:09-07 23:50-09-08 00:10` |
| Lines printed at 07:41, or that mention it | `07:41` |
| The last five minutes | `age:5m` |
| Another length | `age:90s`, `age:2h`, `age:1h30m` |

- **`time:`** takes a time or a date as the Time column shows it: a time in 24 hours, a date as
  month and day (`09-08` is 8 September). A date and a time together are one value, with no
  quotes: `time:09-08 07:35-07:45`.
- **It covers the whole minute, second or day you name:** `07:45` runs to 07:45:59, and
  `09-08` is all of 8 September. A range includes both ends.
- **Without a date,** a time matches on each day in the log, and a range such as
  `time:23:50-00:10` runs past midnight each night. **With a date,** the end is on the same day
  unless you give it its own date. So `time:09-07 23:50-00:10` is refused, and the line under the
  query bar shows how to write it: `time:09-07 23:50-09-08 00:10`.
- A year works only if the Time column shows one: `time:2026-09-08`. A log that counts time from
  the device's start, such as a kernel log, has no dates: there `time:` takes the hours, minutes
  and seconds since the start, as the Time column shows them, such as `time:0:10:29`.
- **A time or a date typed without other words,** and without `time:`, finds the lines printed
  then, and also the lines whose text holds it. The time it names is marked in yellow in the Time
  column.
- **`age:`** takes seconds (`s`), minutes (`m`) or hours (`h`), or hours and minutes together
  (`1h30m`). `age:5m` in a file means the five minutes before the file's last line. In a live capture, it
  means the last five minutes up to now, and older lines drop out as time passes. While the
  capture is paused, it counts back from the moment you paused.
- **`age:`** can stand beside the rest of a query, as in `age:5m level:error` or
  `age:5m -tag:chatty`, but not inside an *or* or after a minus: `age:5m | tag:A` and `-age:5m`
  do not work, and the line under the query bar says so.

**In a live capture of an Android device, `age:` goes by when each line reached this PC, not by
the Time column.** When a capture starts, the lines the device already had arrive together, so
`age:5m` shows them however old they are. `time:` goes by the Time column, as in a file.

Just after a large file opens, the log shows **Indexing…** for a while. A query of text runs at
once; one with fields, such as `tag:`, `time:` or `age:`, waits and then runs by itself.

---

## Lines like this one

- **`like:`** finds messages with one shape, with `*` for the parts that change:
  `like:"Skipped * frames!"` finds "Skipped 31 frames!", "Skipped 112 frames!" and so on. A `*`
  stands for a word with a digit in it, such as a number, a time or an ID, or for a quoted string,
  a URL or a name with two or more dots. It does not stand for a plain word: "Skipped many frames!"
  is not found. Write a real star as `\*`. (Not on plain text tabs.)
- **Paste a log line** into the query bar of a tab of the same kind, and it becomes a filter for
  lines with the same text. In an Android log it keeps the line's tag and message, and leaves out
  the time, PID and level, which differ between captures:
  `tag:NetworkService message:"Reconnected after 2.4s on wlan0"`. In a DLT log it keeps the
  application, context and payload. Paste up to 20 lines to find lines like any of them. The line
  under the query bar says what the paste became, and <kbd>Ctrl+Z</kbd> gives back the plain text.

---

## Patterns, spans and notes

- **`pattern:"Name"`** shows the lines a pattern of this tab finds, whether it is on or off. A
  pattern is a query you saved to color and count lines
  ([Patterns, Analyze and the Library](patterns-analyze-library.md)), so a long query can be
  saved once and used by name.
- **`in:any`** shows lines inside a span. A span is a stretch of the log from a start line to an
  end line, such as one test, and the Spans page lists them by their pair, the rule that finds
  them ([Find, Search and Spans](find-search-spans.md)). `in:"Pairing tests"` shows one pair's spans,
  `in:"Pairing tests#21"` the 21st span, and `in:"Pairing tests#21"+-2m` adds two minutes on either
  side (`±2m` works too). `-in:any` shows the lines outside every span. (Not on plain text tabs.)
- **`has:note`** shows lines you wrote a note on
  ([Bookmarks, notes and sharing](bookmarks-notes-sharing.md)); `-has:note` the others.

`in:` and `has:note` work only in the query bar above the log. Patterns and Search look at each
line on its own, so they cannot use them, and say so: *'in:' can't be used in Search – filter with
it instead*.

---

## Regular expressions

**`~:`** and an expression searches the message, tag and package (in a DLT log, the payload, ECU,
application and context): `~:"fail(ed|ure)"`. **A field's name and `~:`** searches that field
only:

| Android logs | DLT logs |
|---|---|
| `message~:Crash.*` the message | `payload~:volt.*low` the payload |
| `tag~:^Car.*Service$` the tag | `apid~:^NAV` the application |
| `package~:\.maps$` the package | `ctid~:"^(GPS\|RTE)$"` the context |
| `pid~:^1842-` the PID-TID, as shown | `ecu~:^IVI` the ECU |

`label~:`, and in a DLT log `type~:` and `subtype~:`, work too. Put the expression in quotes when
it has a space, a round bracket, `|` or `&`. Expressions use Python's syntax.

<details>
<summary>More about regular expressions</summary>

- Inside quotes, `\"` is a quote and `\\` is one backslash; other backslashes, as in `\w`, stay as
  they are. A few expressions that Python takes are refused, such as groups more than 100 deep.
- **An expression that would run without end is stopped,** such as `~:"(\w+)+\1!"` on a long
  word. A card says **This filter couldn't finish** in place of *No lines match*, and the line
  under the query bar says why. The **Filter on** label at the bottom of the window then shows a
  warning sign, as matches may be missing; point at it for why. It stays until the filter runs
  again and finishes. Search says *This search couldn't finish*, and the Spans page *Spans of …
  couldn't be worked out* for a pair that uses such an expression.
- **Where matching differs from Python:** with **Aa** off, the dotless Turkish `ı` matches neither
  `I` nor `i`, as Unicode's case rules say (Python matches both). In a backreference with case
  ignored, the Kelvin sign (which looks like a K) does not match `k`. An expression that prefers to
  match nothing, such as `a*?`, marks nothing in `aaa`: a filter still shows the line, and Find
  (<kbd>Ctrl+F</kbd>) counts no match there.

</details>

---

## Upper and lower case

Queries ignore upper and lower case until you switch on **Aa** (*Case sensitive*), the button
beside the query bar. With **Aa** on, case must match exactly:

| Query | **Aa** off finds | **Aa** on finds |
|---|---|---|
| `tag:okhttp` | `OkHttp`, `okhttp`, `OKHTTP` | `okhttp` only |
| `connection lost` | `Connection Lost`, `connection lost` | `connection lost` only |

Field names (`TAG:`), level names (`level:WARN`), `is:`, `has:` and the names of patterns and
spans are read in any case, even with **Aa** on.

---

## Saved and recent queries

Every query you run is listed under **Recent**. To keep one, save it. Press <kbd>Alt+Down</kbd> in
the query bar, or select the **Saved and recent queries** button (the clock) beside it: the list
shows your **Saved** queries above the **Recent** ones. Type to filter the list; <kbd>↑</kbd>
<kbd>↓</kbd> and <kbd>Enter</kbd> use a query.

The buttons on a query's row show when you point at it, or move to it with the keyboard:

| To | On the query's row, select |
|---|---|
| Save a recent query | **Save** (☆), or press <kbd>F2</kbd>, and give it a name. It keeps its **Aa** setting |
| Rename a saved one | **Rename** (the pencil), or press <kbd>F2</kbd> |
| Remove one | **Remove** (**×**), or press <kbd>Shift+Del</kbd>. It stays, dimmed, until the list closes: **Bring back** (↶) or <kbd>Ctrl+Z</kbd> puts it back |
| Give a saved one to someone | **Export…**, which writes a `.json` file |

**Clear recent** empties the recent list; saved queries stay. **Import…**, at the bottom of the
list, brings in an exported query. If its name is taken, choose **Replace**, **Rename…** or
**Cancel**.

<details>
<summary>Writing a saved query file by hand</summary>

A saved query file holds its `version`, `name` and `query`:

```json
{
  "version": 2,
  "name": "Crash logs",
  "query": "level:error tag:AndroidRuntime,System.err \"FATAL EXCEPTION\""
}
```

</details>
