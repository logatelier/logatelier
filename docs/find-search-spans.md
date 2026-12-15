# Find, Search and Spans

Three ways to look for lines without losing your place in the log:

| Tool | Answers | Hides lines? |
|---|---|---|
| **Find**&nbsp;<kbd>Ctrl+F</kbd> | *Where is the next "timeout" in what I see?* | No: it jumps from one hit to the next |
| **Search**&nbsp;<kbd>Ctrl+Shift+F</kbd> | *Which lines in the whole log say "timeout"?* | No: it lists them in a page below the log |
| **Spans**&nbsp;<kbd>Ctrl+Shift+I</kbd> | *How long did each test, each app start, each map update take?* | No: it lists them in a page below the log, until you choose to show one span |

To show only some lines, filter with the query bar instead: see
[The query language](query-language.md).

| To | See |
|---|---|
| Jump to each place a word appears | [Find in the log](#find-in-the-log) |
| List every line that matches | [Search](#search) · [Search several tabs](#search-several-tabs) · [Compare tabs](#compare-tabs) |
| Time each test, app start or map update | [Time something with a span](#time-something-with-a-span) · [The pair's card](#the-pairs-card) · [The Spans list](#the-spans-list) · [How a span ends](#how-a-span-ends) |
| Keep, share or export spans | [Keep and share pairs](#keep-and-share-pairs) · [Export spans](#export-spans) |

---

## Find in the log

To find each "timeout" in what the log shows:

1. Press <kbd>Ctrl+F</kbd> (**Edit → Find…**). A bar opens over the log.
2. Type `timeout`. The log jumps to the first hit at or after the line you are on. Hits are
   yellow, the one you are on orange, and the bar counts them: **3 of 42**.
3. Press <kbd>Enter</kbd> or <kbd>F3</kbd> for the next hit, <kbd>Shift+Enter</kbd> or
   <kbd>Shift+F3</kbd> for the one before. After the last, it goes round to the first.
4. Press <kbd>Esc</kbd> to close the bar. <kbd>F3</kbd> brings it back with the same text, at the
   next hit.

Beside the field:

| Option | Key | Finds |
|---|---|---|
| **Aa** Match case | <kbd>Alt+C</kbd> | `Timeout` but not `timeout` |
| **ab** Whole word | <kbd>Alt+W</kbd> | `port` but not `report` |
| **.\*** Regular expression | <kbd>Alt+R</kbd> | A pattern, such as `took \d{4,} ms` |

- **To find words from a line,** select them in one column of the line and press
  <kbd>Ctrl+F</kbd>.
- **Your last ten searches** come back with <kbd>↑</kbd> and <kbd>↓</kbd> in the field, or
  <kbd>Alt+↓</kbd> for the list.
- **Find looks at what the log shows:** the lines your query lets through, with the
  [labels](decoded-values.md) and the words of your
  [observations](bookmarks-notes-sharing.md) on them, one column at a time. A phrase that runs from
  the tag into the message finds nothing. A column you hid is not searched.
- **In the Search list, or the Analyze list of a pattern's lines,** <kbd>Ctrl+F</kbd> finds among
  its lines in the same way.

<details>
<summary>More about Find</summary>

- Two hits on one line count as two. With no hit chosen, the bar says **42 hits**.
- A column left out only because there was no room is searched, and comes back to show a hit.
  The Delta column is never searched.
- In the Search list, the words you searched for stay yellow, and Find's hits are orange there,
  the one you are on the brightest.
- The options are the same in every Find bar and stay as you set them; the text is each bar's
  own. Change an option in one bar, and that bar finds again from your line; every other open
  bar counts its hits again and stays where it is.

</details>

---

## Search

To list every line that says "timeout", while the log stays as it is:

1. Press <kbd>Ctrl+Shift+F</kbd> (**Edit → Search the log**). The **Search** page opens below the
   log.
2. Type `timeout` and press <kbd>Enter</kbd>. It lists every line of the whole log that matches,
   and says what it found, such as *5,234 hits in 1,812 lines*.
3. Double-click a line, or press <kbd>Enter</kbd> on it, to go to it in the log. **Go → Back**
   (<kbd>Alt+Left</kbd>) returns to where you were.

Search takes the same queries as the query bar above the log, all but `in:` and `has:note`:

- Words typed together are one phrase, looked for in the message, tag and package, in upper or
  lower case. To make case count, select **Aa** (*Case sensitive*) beside the field: it searches
  again at once.
- Fields, *or* and *not* work too: `tag:lmkd | is:crash` in an Android log (`|` means *or*),
  `apid:NAVI timeout` in a DLT log. See [The query language](query-language.md).

- **To search for a line's message,** right-click it → **Search for this message** (in a DLT
  log, **Search for this payload**; in plain text, **Search for this line**). With words selected
  in it, **Search for it** searches for those.
- If the query bar hides the line you double-click, or a Live tab no longer has it, the app says
  so.
- Your [patterns](patterns-analyze-library.md), the saved queries that color lines, do not change
  what Search finds. To list only the lines a pattern finds, add `pattern:"name"` to the query.
- Each tab has one search at a time. The field keeps your past queries, as the query bar does.

The buttons beside the list:

| Button | Does |
|---|---|
| **Save this search as a pattern** (**+**) | Makes a pattern of the query. See [Patterns](patterns-analyze-library.md) |
| **Bookmark every line listed here, up to 10,000** (the bookmark icon) | Bookmarks every listed line. With more than 10,000, it bookmarks none and says so. Only when searching one tab |
| **Clear the search** (the trash-can icon) | Ends the search |

---

## Search several tabs

The button beside the Search field says where Search looks. Click it to choose, or use
**Edit → Search in**. In a narrow window, the button is under the **More** button (**⋯**) at the
right of the Search page's row, as **Search in**.

| Choose | To search |
|---|---|
| **This tab** | The tab in front |
| **This group** | Every tab in the front tab's [group](tabs-windows.md#tab-groups). The button then shows the group's name |
| **All tabs** | Every open log tab, also those in other windows |

Each choice keeps its own search. The first time you switch to one, it takes the words you
typed and searches with them right away. When you switch back, each shows its search as you left
it.

With **This group** or **All tabs**, the list shows each tab's lines under a row with the tab's
name and what it found there (*1,744 hits in 1,151 lines*). A click on the row folds its lines; another shows them.
Double-click a line to go to it in its tab, and **Back** (<kbd>Alt+Left</kbd>) returns. Copying
from the list puts each tab's name above its lines.

A group's search shows only on that group's tabs; any other tab shows its own search. To go back
to one tab's search, choose **This tab**.

<details>
<summary>More about searching several tabs</summary>

- File tabs come first, starting with the one in front, then Live and console tabs. A tab where
  nothing was found has no row, except one whose kind of log lacks a field you used, such as
  `apid:`, or whose search could not finish: its row says why.
- Each tab's lines use its own kind's columns and line numbers, as in that tab.
- Tabs not loaded yet, after a restart for example, are searched from their files without
  loading them. A file that cannot be opened keeps its row, such as *Couldn't open kernel.log*; the
  next search tries it again. A file too big for the free memory is searched in its newest lines,
  and its row says how many.
- `pattern:"Crashes"` means each tab's own pattern of that name; a tab without one finds nothing.
- If the filter of the line's tab hides it, the app goes to the tab, not the line, and says so.

</details>

---

## Compare tabs

To read two or three tabs' lines one above the other, such as yesterday's run and today's:

1. Search **All tabs** or **This group**.
2. Right-click a tab's row, or one of its lines → **Compare with** → another tab.

Each tab gets a band of its own, scrolling on its own. Right-click a band → **Compare with** adds
a third. A band's **Take out of the comparison** button (**×**) takes it out. **Back to the list**
returns. A new search runs in every band, and <kbd>Ctrl+F</kbd> finds in all of them at once.

---

## Time something with a span

A span is a stretch of the log from a line that starts something to a line that ends it:

| Span | Starts at | Ends at |
|---|---|---|
| An&nbsp;Android&nbsp;test&nbsp;case | `TestRunner: started: testPairPhone(…)` | `TestRunner: finished: testPairPhone(…)` |
| An&nbsp;activity&nbsp;that&nbsp;opens | `ActivityTaskManager: START u0 {… cmp=com.example/.Main} …` | `ActivityTaskManager: Displayed com.example/.Main …` |
| An&nbsp;ECU's&nbsp;map&nbsp;update&nbsp;(DLT) | `started: map update` | `finished: map update` |

<p align="center">
<img src="../images/spans.png" alt="Spans: each drive of a car's day, how long it took and how it ended" width="100%">
</p>

A **pair** is the rule that finds them: a start pattern, an end pattern and a title. The
**Spans** page (<kbd>Ctrl+Shift+I</kbd>, or **View → Dock pages → Spans**) lists the spans of a
pair, how long each took and how it ended.

To time each test in a log:

1. Right-click a test's start line, such as `TestRunner: started: testPairPhone(…)`, and choose
   **Start a span here…**. The pair's card opens. Its start pattern, made from the line, finds
   every line with the same tag and first word, so every test's `started:` line. The rest of each
   line, such as `testPairPhone(…)`, becomes that span's name.
2. Beside **Ends at**, select **Pick from log…**. The card hides while you click the test's end
   line, such as `finished: testPairPhone(…)`, or press <kbd>Enter</kbd> on it.
3. The **Title** is filled in from the line's tag. Change it if you like, such as to
   `Pairing tests`, and select **Save**.

The **Spans** page now lists every test: *Pairing tests #1*, *#2* and so on, when each started, how
long it took, and how it ended. Double-click one to show it in the log.

To fail the tests that log a `failed:` line, edit the pair (right-click its chip above the list),
use **Add…** under **Count** to add a pattern for that line, and set it to **Fail if seen**.

**Check that the patterns match only the lines you mean.** Patterns made from an activity's
*START* and *Displayed* lines match every activity, so another activity's line could end the
span. Select **Edit…** beside them to name one activity, such as `com.example/.Main`.

For the end pattern to find only end lines, the end line's first word, or its tag (in a DLT log,
its APID or CTID), should differ from the start line's, as `finished:` differs from `started:`.
You can also right-click the end line → **End a span here…**, or start from the **New pair**
button at the top of the Spans page (once a pair exists, **Pair → New pair…**). Spans need times
on the lines: a log without times has none.

<details>
<summary>Lines a test script can write for spans</summary>

Android's test runner writes `started:` and `finished:` lines under the tag `TestRunner`. A script
without such lines can write its own, under a tag of its own:

```
adb shell log -t PAIR_TEST "start pair_phone"
adb shell log -t PAIR_TEST "end pair_phone PASS"
```

Lines written with `log -t` go into the device's own log, so anyone who takes a capture or a bug
report from it gets them too. On a serial console, a script can `echo` such lines instead. The
app adds no lines of its own to a device's log.

</details>

---

## The pair's card

| Field | What it does |
|---|---|
| **Title** | The pair's name. Its spans are named *Pairing tests #1*, *#2*… Two pairs cannot have one title |
| **Starts at** / **Ends at** | The patterns of the start and end lines. **Edit…** changes them |
| **Also ends on** | Optional: a line that cuts a span short, such as a reboot |
| **Count** | Other patterns to look for in each span, each set to **Count** (only counted), **Fail if seen** (one such line fails the span) or **Fail if missing** (a span without one fails) |
| **Give up after** | A span still open this long ends as *timed out*. 30 minutes by default; once the pair has spans, the card shows how long the slowest took |
| **Same PID** | Pairs a start and an end only within one process. For tests run in several processes at once |
| **A new start ends the open span** | Off by default. For a test runner that moves on when a test hangs |
| **On for every log** | On by default: keeps the pair in your library, for other logs too. See [Keep and share pairs](#keep-and-share-pairs) |

A pair's patterns are its own copies: changing your patterns leaves the pair as it is.

---

## The Spans list

One row per span, in log order: its number, its name, when it started, how long it took, how it
ended, and how many lines it holds. A pattern the pair counts gets a column of its own.

- A span that took twice the usual time or more shows its duration in yellow, with
  how many times the usual: *4.1s 7.1×*. *The usual* is the middle of the spans' times.
- A small button per pair, named by its title, sits above the list. Right-click it to edit its
  pair. For a pair in your library, it also offers **Off for this log**; **Pair → From the
  library** turns it back on.
- The **Group by name** button (the tree icon, beside **Pair**) puts one row per name with its
  spans under it: for a night of the same tests run again and again.
- The footer sums them up: *206 spans · 13:49–13:51 · usually 580ms · 1 no end*.
- Click a column's title to sort; a third click goes back to log order.
- <kbd>F7</kbd> and <kbd>Shift+F7</kbd> (**Go → Next span**, **Previous span**) show the next or
  previous span.

**To show a span in the log,** double-click it, or press <kbd>Enter</kbd>. `in:"Pairing tests#21"`
goes first in the query bar, and the rest of your query stays. To see the whole log again at that
span, press <kbd>Ctrl+Enter</kbd> (right-click → **Show in whole log**): the `in:` term goes, the
rest of the query stays, and the span stays marked.

**Around**, above the list, picks how much to show with a span: **Only the span** (by default),
**±10 s**, **±30 s**, **±2 min**, **±10 min**, or **Whole log**, scrolled to the span's start.
<kbd>Ctrl+Enter</kbd> shows the whole log whatever **Around** says. A thin line across the log
marks where a span starts and ends.

Durations come from the times on the lines. If the device's clock jumped during a span, the jump
is not counted in its duration.

---

## How a span ends

| The list says | When |
|---|---|
| *ended* | Its end line came |
| *ended&nbsp;by&nbsp;…* | Its **Also ends on** line came, such as a reboot |
| *timed&nbsp;out* | It was open longer than **Give up after**. If its end line came later, it says how late. While a live capture is paused, no span times out |
| *no&nbsp;end&nbsp;·&nbsp;next&nbsp;span&nbsp;started* | A new start came first, with **A new start ends the open span** on |
| *no&nbsp;end&nbsp;·&nbsp;device&nbsp;lost* | The device went away during a live capture: unplugged, restarted, or a serial port gone. A saved copy of that capture, opened again, ends its spans there too |
| *no&nbsp;end&nbsp;·&nbsp;log&nbsp;ends* | The file ends before its end line |
| *open* | It has not ended yet, on a live capture or a file still being written. *open long* once it has been open three times longer than usual |

A start inside an open span belongs to that span, so a retry does not split a test; the list says
so, such as *ended · 1 start inside*. With **A new start ends the open span** on, the new start
ends the open span instead.

<details>
<summary>Spans on a Live tab</summary>

- Lines dropped before the Spans page could read them are not counted, and the page says so.
- As a Live tab drops its oldest lines, the list keeps their spans and numbers. A pair you add or
  change lists its spans from the oldest line the tab still has; a pair you only rename keeps its
  spans.
- *timed out* goes by the lines' own times; a span with no line yet after its start goes by the
  device's clock. A serial console's lines have the time they reached this PC.

</details>

---

## Keep and share pairs

- **On for every log** keeps a pair in your library: its spans are worked out in every log and
  recording you open, except a log with no times, one where you chose **Off for this log**, and a
  tab with its own pair of the same title.
- **Pair → Manage pairs…** lists the library, each pair with a switch, an **Edit** button (the
  pencil) and a **Delete** button (the trash can). **Delete** takes the pair out of every log at
  once, with no **Undo**. So does **Remove from the library** when you right-click its button
  above the list.
- **Pair → Export pairs…** writes the pairs shown to a `.json` file, each with copies of its
  patterns. **Pair → Import pairs…** adds a file's pairs to your library, on for every log. A pair
  whose title your library already has is left out.

A pairs file holds pairs with their own patterns; a pattern pack holds patterns only. Each has its
own **Import**: share both if others need both.

---

## Export spans

**Export spans**, the button on the Spans page, writes the selected spans, or all of them if none
is selected. The list's right-click menu has **Export span #3…** and **Export all spans…**. It can
write:

- **A .log**, for one span only. It holds only log lines.
- **One .zip**, or **A folder**, holding the lines (as a `.txt`), the pair, each span's record
  (`.spans.json`), and a table of them you can read anywhere (`.spans.md`).

> [!WARNING]
> **Before you share a `.zip`, know that it holds more than the lines.** Within each span's
> stretch, it also takes your notes on those lines, your observations, your device actions (the
> rows the app adds when you use it to change something on a device), and the package names of the processes. A **.log** or a folder keeps these on this PC
> instead. To share a log without them, use **File → Make a copy to share…**: see
> [Your data](your-data.md).

> [!NOTE]
> **Around each span** is **±2 min** by default, for a `.log` too: the export also has the lines
> from the 2 minutes before and after each span, outside the spans. To export only the spans'
> own lines, choose **Only the spans**.

Opening the `.zip` later, or the folder's `.txt` with its `.spans.json` beside it, brings the
spans back as they were, even if your library has a pair of the same title.

<details>
<summary>More about exporting spans</summary>

- The `.spans.json` and `.spans.md` name the log file the spans are from. From a Live tab or a
  console they do not name the device or the address; the log's lines can still hold them.
- If the query does more than show spans, the card offers **Only lines matching the filter**,
  off by default. It is greyed while that filter runs, if the query has a mistake, or if the filter
  cannot finish; point at it to see why.
- The file has the lines there are when you press **Export**, so on a live capture its number of
  lines can differ from the card's. With no line to write, the card says `0 lines` and **Export**
  is greyed.
- The `.spans.json` opens only with the `.txt` it was exported with. Another log of the same name
  beside it opens without those spans.
- In an opened spans export, your library's pairs are worked out on its lines too, but the spans
  shown are the ones saved, numbered and ended as they were.

</details>
