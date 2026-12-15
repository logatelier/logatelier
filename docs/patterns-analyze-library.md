# Patterns, Analyze and the Library

A pattern is a search you keep, with a name and a color. While it is on, it marks the lines it
finds in the log, counts them, and draws a small chart of when they happen. It hides no lines:
the log stays whole around them.

For example, a pattern named *Undervoltage* with the query `Undervoltage` marks every line that
says so in a car's log, shows how many there are beside its name, and its chart shows when the
voltage dropped during the day.

<p align="center">
<img src="../images/patterns.png" alt="Five patterns on a car's day: their lines marked in the log, their counts and charts in the Patterns panel, and Analyze listing what they found" width="100%">
</p>

The few words this page uses:

- **Pattern:** a query you keep, with a name and a color, in the **Patterns** panel at the right
  of the log. Each tab has its own patterns; to use them in another log, keep them in the Library.
- **Group:** patterns kept together under one name, such as *Power* or *Boot*, to fold or
  switch on with one click.
- **Analyze:** a page under the log that lists the lines all your patterns find, together, in log
  order.
- **Library:** where patterns are kept for other logs and later days. To share patterns with
  someone else, save them in a **pack file**.

| To | See |
|---|---|
| Make a first pattern | [Your first pattern](#your-first-pattern) |
| Make one from words in a line, or from a search | [Other ways to make a pattern](#other-ways-to-make-a-pattern) |
| Change a pattern's name, color or look | [The pattern's card](#the-patterns-card) |
| Switch patterns on and off, or keep them in groups | [Switching patterns on and off](#switching-patterns-on-and-off) · [Groups](#groups) |
| Read what patterns found | [Marks in the log](#marks-in-the-log) · [The Analyze list](#the-analyze-list) · [Charts](#charts) |
| Be told when a live capture shows a line | [Alerts](#alerts) |
| Keep patterns for other logs, or share them | [The Library](#the-library) · [Copy and paste](#copy-and-paste) · [Pack files](#pack-files) |
| Mark a word by hand, without a pattern | [Word highlights](#word-highlights) |
| Fix a pattern with a warning sign | [When a pattern cannot run](#when-a-pattern-cannot-run) |

---

## Your first pattern

Say a car's head unit restarts now and then, and you think the voltage drops first.

1. Open the **Patterns** panel: select the **Patterns** button above the log, or choose
   **View → Patterns panel** (<kbd>Ctrl+E</kbd>).
2. At the foot of the panel, select **Pattern** (the button with a plus sign). A pattern's card
   opens.
3. In **Query**, type `Undervoltage`. In **Name**, type *Undervoltage*. If you leave the name
   empty, the pattern is named after its query.
4. Keep the color the card picked, or choose another.
5. Select **Save**.

Each line the pattern finds now has a small bar in its color at the left edge of the log, before
the line numbers. The panel shows how many lines it found, and its chart shows when they happen
over the log.

To see those lines together, open **Analyze**: **View → Dock pages → Analyze**
(<kbd>Ctrl+Shift+A</kbd>). It lists them in log order. Double-click one to go to it in the log.

A second pattern, such as *Car power* for `tag:CAR.POWER`, shows beside the first in Analyze, in
its own color, so you can see what happened just before each voltage drop.

You write a pattern's query as in the query bar above the log
([The query language](query-language.md)). All its words work except `in:` and `has:note`: those
go by your spans and notes, and a pattern goes by the line alone. Use them in the query bar
instead. A pattern can also use another pattern
by name: `pattern:"Crashes"`. Some more:

| Pattern | Query |
|---|---|
| Crashes (Android) | `is:crash` |
| Calls to one server (Android) | `tag:OkHttp message:api.example.com` |
| Audio errors (DLT) | `apid:SND level:error` |
| Navigation timeouts (DLT) | `apid:NAVI payload:timeout` |
| Errors, but not one noisy tag's (Android) | `level:error -tag:StartupProbe` |

---

## Other ways to make a pattern

- **From words in a line:** select words in one line's message, or a whole tag, package or PID
  (in a DLT log, a whole ECU, APID or CTID). Then right-click → **Highlight → Make a pattern…**.
  The card opens with a query for what you selected: `message:"…"` for words in an Android
  message, `payload:"…"` in a DLT log, `tag:…` for a tag, and the words alone in a plain text
  file.
- **From a search:** the **+** beside the Search field opens a pattern's card with that search in
  it. See [Search](find-search-spans.md#search).
- **From the Patterns panel:** right-click a pattern, or the empty space below the patterns, and
  choose **New pattern…**.

When the panel is narrow, the buttons at its foot show only their icons. In a narrow window, the
**Patterns** button moves into the **More actions** menu (**⋯**) above the log.

---

## The pattern's card

A double-click on a pattern opens its card again.

| Part | What it does |
|---|---|
| **On** (the switch by the title) | Off keeps the pattern in the list, but it finds nothing |
| **Name** | What the panel and Analyze call it. Two patterns in one tab cannot share a name, in any case: the card says so under **Name**, and **Save** stays greyed |
| **Query** | What it finds. **Aa** in the field makes it match upper and lower case exactly |
| **Color** | One of sixteen colors. **More colors…** has 48 more, and a field for an exact color code such as `#c96642` |
| **In Analyze** | How its lines look in the Analyze list: **Line tint** (a tint of its color behind the line, by default), **Line color** (the text in its color) or **Plain** |
| **Fill matched words** | **Analyze** and **Log**, each on or off: the words it found drawn on a block of its color. Off by default, but on for a pattern made from a [word highlight](#word-highlights) |
| **When&nbsp;it&nbsp;matches&nbsp;in&nbsp;Live** | **Notify**, **Play sound**, **Pause capture**. See [Alerts](#alerts) |
| **Description** | What the pattern is for, and what a line it finds means |
| **Delete pattern** | On a saved pattern: deletes it right away |

**Delete pattern**, and other deletes on this page, show a message at the log's bottom-right
corner with **Undo**, which brings back what you deleted.

Under **Fill matched words**, a sample line shows how the Analyze list will look, and changes as
you change the color and the look.

A new pattern takes a color the tab does not use yet, or else the one it uses least. The sixteen
colors are adjusted to stay readable on each theme. A color from **More colors…** stays the
same on every theme.

---

## Switching patterns on and off

Each pattern's checkbox switches it on and off. A click on the row only selects it; a click on
the checkbox, or <kbd>Space</kbd> on the row, switches it. A pattern that is off stays in the
list. Where its count was, it shows a short dash (**–**): an off pattern is not counting, so it
shows no number, not even 0. A pattern whose query has a mistake shows a warning sign instead, on
or off.

| To | Do |
|---|---|
| Have one pattern on, the rest off | Right-click it → **Only this one on**, or <kbd>Alt</kbd>+click its checkbox. No lines are hidden in the log |
| Undo that <kbd>Alt</kbd>+click | <kbd>Alt</kbd>+click the same checkbox again, before you change anything else in the list |
| Switch every pattern on | Right-click the list or a pattern → **All on** |
| Edit a pattern | Double-click it, or right-click → **Edit…** |
| Copy a pattern to change it | Right-click → **Duplicate**. The copy goes under it, named *… copy* |
| Delete patterns | Right-click → **Delete**, with **Undo** |
| Change the order | Drag a pattern up or down. Patterns in groups stay above the others |

> [!NOTE]
> **The order decides a line's color in Analyze.** When several patterns find the same line, it
> takes the color of the one highest in the list. So a broad pattern high up, such as
> `level:error`, can hide the color of a narrower one below it, such as *Crashes*. Put the
> patterns that matter most at the top. Each pattern still counts the line, and the bar at the
> log's left edge shows up to three patterns on it.

Keys for the list are in [Keyboard shortcuts](keyboard-shortcuts.md#in-the-patterns-panel).

---

## Groups

A group keeps patterns together, so you can fold them or switch them all with one click:
*Power*, *Network*, *Boot*.

- **Make one:** select the **Group** button at the foot of the panel, or right-click the list or
  a pattern → **New group…**, and give it a name. Patterns you selected first
  (<kbd>Ctrl</kbd>+click, <kbd>Shift</kbd>+click) move into it. If the tab already has a group of
  that name, they move into that one.
- **Move patterns into one:** drag them onto the group's row. Once the tab has a group, you can
  also right-click → **Move to group** → a group, or **No group**.
- **Use the group's row:** its arrow folds it, and its checkbox switches all its patterns. The
  checkbox shows a dash when only some are on; a click then switches them all on. With the
  keyboard on the row, <kbd>←</kbd> and <kbd>→</kbd> fold and open it.
- **Right-click a group** for **Rename…** (<kbd>F2</kbd>), **Turn all on** (or **Turn all off**),
  **Save to Library**, **Ungroup** and **Delete group**. **Ungroup** keeps the patterns, in no
  group, and has no **Undo**. **Delete group** deletes its patterns too, with **Undo**.

---

## Marks in the log

Each line a pattern finds gets a small bar in the pattern's color at the left edge of the log. A
line that several patterns find shares one bar, split into a band of each pattern's color: up to
three, the highest in the list on top. With the line numbers column hidden (**View → Columns →
Line numbers**), the bar still shows, in a narrow strip of its own.

When you add, change or switch on a pattern, it marks its lines once it has counted them: right
away on most logs, in a few seconds with 300 patterns on a 10-million-line log. The other patterns keep
their marks meanwhile.

With **Fill matched words → Log** on, the words a pattern found are also drawn on a block of its
color in the log, the pinned lines and the **Selected line** panel, but not in the Search list.
For a field, the fill covers that column: `tag:OkHttp` fills the tag, `level:error` the level
letter (in a DLT log, the subtype). `is:crash` finds whole lines, not words, so it fills nothing.
Keep the fill for the few patterns that matter most: the more words are filled, the less each one
stands out.

---

## The Analyze list

**View → Dock pages → Analyze** (<kbd>Ctrl+Shift+A</kbd>) lists every line found by the patterns
that are on, in log order, each in its pattern's color. So with one pattern for crashes and
another for memory warnings, you see both kinds of line in the order they happened, and can tell
which came first.

- **The patterns decide what it shows,** not the query bar: a filter there does not narrow the
  list. The one exception is a [span](find-search-spans.md), a stretch of the log from a start line
  to an end line. When you show a span from the Spans page, the list and the counts cover only that
  span, and any minutes added around it (such as `in:"Pairing tests#21"+-2m`). The charts then count only its lines, but their timeline
  still covers the whole log.
- **Colors here come from patterns,** your word highlights and Find, never from levels. Each line
  keeps its level letter, such as `E`.
- **What happened between the lines shows in log order too:** your
  [observations](bookmarks-notes-sharing.md), your device actions (the rows the app adds
  when you use it to change something on a device, such as a property set), and, on a live
  capture or a console, the device going away and coming back. They are not counted, and a list with
  no lines shows none of them.
- **On a live capture, the list follows the log:** each new line a pattern finds joins it, and
  the old lines the tab lets go at its line limit leave the list too.
- **To go to a line in the log,** double-click it or press <kbd>Enter</kbd>. If the query bar's
  filter hides it, the status line says so.
- **To step through the lines in the log itself,** press <kbd>F4</kbd> and
  <kbd>Shift</kbd>+<kbd>F4</kbd> (**Go → Next pattern line**, **Previous pattern line**), once
  Analyze has finished counting. After the last line it starts again at the first. Lines the
  filter hides are skipped, and the status line says how many.

<kbd>Ctrl+F</kbd> finds words in the list, your observations' words included. When you add,
change or switch off a pattern, the line you are reading stays where it is.

---

## Charts

When the Patterns panel is wide enough, each pattern that is on has a small chart beside its
count. To make the panel wider, drag its left edge. A chart shows when the pattern's lines happen.
Every chart uses the same timeline, so one moment is at the same place in each.

- **Point at a bar** to see the time or lines it covers, and its count.
- **Click a chart**, or right-click → **Open chart**, to see it big. Click a bar there to go to
  its first line, if the filter shows it. Double-click the big chart to zoom out one step.
- **Drag across the big chart** to zoom every pattern's chart to that stretch. The counts then
  count that stretch alone, and a chip at the top of the panel, such as `01:20–01:40 ×`, says so.
  Its **×** zooms every chart back out to the whole log, however many steps you zoomed in, and
  the counts count the whole log again.
- **Point at a pattern's name** for a tooltip with its description, its query, its alerts and,
  once it is counted, its exact count and its first and last lines.

In a file whose lines have times, the timeline is those times, once they have all been read. On a
live capture, and in a file without times, it is equal stretches of lines, such as
`Lines 1,201–3,400 ×` on the chip.

<details>
<summary>Where the device's clock jumped</summary>
<p></p>

Point at the chart's bar at that place to see what the clock did. **Preferences → Appearance →
Lines at time jumps**, off by default, also marks the place with a dotted line. In a file, a step
forward of less than a day counts as time passing, and a step back of up to 5 minutes as lines out
of order, so neither is a jump. A board without a clock battery that starts on 1 January and is
then set by the network does not stretch a file's chart over months.

</details>

---

## Alerts

On a live capture or a serial console, a pattern that is on can tell you when it finds a line.
Switch these on in its card, under **When it matches in Live**:

| Switch | Does |
|---|---|
| **Notify** | Asks Windows for a desktop notification with the line's text, and marks the app's taskbar button until you come back to it. Windows may not show the notification, for example in Do not disturb |
| **Play&nbsp;sound** | Plays the system's alert sound |
| **Pause&nbsp;capture** | Holds the log still at the line, as **Pause** does. Lines keep coming in, within [the tab's limits](live-capture.md#how-many-lines-a-tab-keeps). A banner names the pattern, with **Show line** and **Resume** |

All three are off by default. **Notify** and **Play sound** alert at most once every 5 seconds for
each pattern in a tab. If several patterns find one line, only the highest one in the list with
**Notify** or **Play sound** on alerts. A file never alerts, not even one that is still being
written.

> [!WARNING]
> **While the tab is paused, by you or by a pattern, no pattern alerts.** A pattern with **Pause
> capture** keeps the tab paused until you select **Resume**. If you leave a capture running
> unwatched, every later **Notify** and **Play sound** waits until then. **Resume** checks the
> lines the tab still holds from the pause, and one of them can pause it again.

**Notify** can put a line's text on your screen, even when the app is not in front. Nothing in it
is masked.

When **Only this one on**, or its <kbd>Alt</kbd>+click, switches off patterns whose alerts were on,
the message on a Live or console tab names them, with **Undo**.

---

## The Library

The Library keeps patterns and groups for other logs and later days. Open it with the
**Library** button at the foot of the Patterns panel.

| Part | Holds |
|---|---|
| **Your&nbsp;patterns** | The five patterns you used last, from any tab, newest first. **Show all** lists the rest too, with a filter. A pattern counts as used when you add it to a tab or change its name, query or **Aa**, not when you switch it on or change its look |
| **Groups&nbsp;for&nbsp;this&nbsp;log** | The groups you saved and the pack files you imported that fit this log (see below). **Show all** lists the others too, and the heading becomes **Your groups**. In a log without tags, it is **Your groups** from the start |

- **Add to this tab:** point at a row and select its **+**, or reach the row with the arrow keys
  and press <kbd>Enter</kbd>. On a group's row, **+** adds the whole group. Click a group's row to
  see its patterns: **Add all** adds every one, and **+** adds one.
- **Nothing twice:** a pattern the tab already has (one of the same name, or of the same query and
  **Aa** setting) shows a tick in place of **+**. If the tab already has some of a group's
  patterns, the button adds only the others, such as **Add 3 more**.
- **Keep a group:** right-click it in the Patterns panel → **Save to Library**. Its patterns are
  saved as switched on. If the Library already has a group of that name, the item reads **Update
  in Library** and replaces that group's patterns.
- **Remove from the Library:** the **×** on one of your patterns or groups. The row stays dimmed,
  marked *removed*, with **Bring back** (**↶**) until the Library closes. <kbd>Ctrl+Z</kbd> brings
  back the last one removed.

**Which groups are listed for this log:** the Library looks at the tags that a group's patterns
name with `tag:`. A group is listed if the log has at least one of those tags. So a group made for
a car's Bluetooth tags is not listed for a phone's log that has none of them. A group whose patterns
name no tag is listed for every log, and so is every group in a log with no tags, such as a DLT
log.

---

## Copy and paste

To copy patterns to another tab or window:

1. Select patterns, or a group's row, and press <kbd>Ctrl+C</kbd> (or right-click → **Copy**).
   You can copy up to 300 patterns at once.
2. In the other tab's Patterns panel, press <kbd>Ctrl+V</kbd> (or right-click → **Paste 3
   patterns**, for example).

Each pattern comes on or off, as it was copied, **with its alerts**. On a Live or console tab, a
pattern that comes on can alert or **pause the capture** right away; the message names the ones
whose alerts are now on. Patterns the tab already has are skipped, and the message says so.
**Undo** takes the paste back.

A copied group joins the tab's group of the same name, or comes in as a new one. The clipboard
holds the same text as a pack file, so you can also send it in a chat that keeps it exactly as
written.

---

## Pack files

A pack file holds patterns and their groups, to hand to a teammate or keep with a project. Their
descriptions go with them, and nothing in the file is masked, so check what you wrote before you
share it.

- **Export:** in the Library, select **Export…**. It writes all this tab's patterns, on or off,
  with their groups, to a `.json` file.
- **Import:** in the Library, select **Import…**. It adds the file's patterns that this tab
  does not have, and keeps a copy in the Library's groups. Patterns in no group come into a group
  named after the pack. As with a paste, they come in with their alerts. The Library does not follow
  the file: import it again when it changes.

A pattern counts as already in the tab if the tab has one of the same name, **even if that one
looks for something else**. If the tab has them all, a card says **Already in this tab**, and
nothing changes. If the Library already has a group of the pack's name with other patterns in it,
**Import** asks: **Replace in Library**, **Keep both…** (the file's under a new name) or **Leave
Library as is**. Each way, the tab gets the patterns it does not have. **Cancel** imports nothing.

**Import…** also reads two files from other tools:

- **The pattern list a text editor's Analyse plugin saves** (`.xml`). Each entry comes in as a
  pattern, in its group. Entries that were off or hid lines in the editor, or cannot work the same
  way here, come in switched off, with a note saying why. Then, except on a binary `.dlt` or plain
  text tab, the app checks the patterns that are on against the log. **The check can rewrite a
  pattern, and its copy in the Library, to find what the editor found**, or add a note about what
  differs. A message says what changed, with **Undo**.
- **A DLT viewer's filter file** (`.dlf`), on a DLT log's tab. Each filter comes in as a pattern
  with its name. One that was off in the file, hid lines, or cannot work the same way here (such as
  a search of the header line the viewer prints) comes in switched off, with a note saying why. For
  one that hid lines, the note gives the term to type in the query bar.

<details>
<summary>Details for pack file writers</summary>
<p></p>

> A pack file is JSON: `groups`, each with its own patterns, and `patterns`, those in no group.
> The app writes one pattern a line, but reads any layout. The file needs its `format`, its
> `version` (2) and a `name`. A pattern needs only its `query`; one without a `name` is named
> after its query.
>
> ```json
> {
>   "format": "logatelier-analysis", "version": 2,
>   "name": "Car power",
>   "groups": [
>     {"name": "Power", "patterns": [
>       {"query": "apid:PWRM level:error", "name": "Power errors", "color": "coral"},
>       {"query": "apid:PWRM payload:undervoltage", "name": "Undervoltage", "color": "orange", "notify": true}
>     ]}
>   ],
>   "patterns": [
>     {"query": "level:fatal", "name": "Fatal messages", "color": "blue"}
>   ]
> }
> ```
>
> `color` is one of the sixteen names, which follow the theme: `blue`, `green`, `pink`, `khaki`,
> `violet`, `teal`, `periwinkle`, `mauve`, `lilac`, `sea`, `indigo`, `orchid`, `sky`, `orange`,
> `coral`, `brick`. Or an exact `#rrggbb`, which stays the same on every theme. Left out, or any
> other name, and the pattern takes the next color the tab does not use.
>
> A pattern can also have `case_sensitive`, `enabled` (`false` brings it in switched off),
> `highlight` (its **Fill matched words**: `"analyze"`, `"log"`, or `"text"` for both), `analyze`
> (its look in Analyze: `"text"` for **Line color**, `"plain"` for **Plain**), `notify`, `sound`,
> `pause` and `note`.
>
> A file holds at most 300 patterns and 1 MB (1,000,000 bytes). A query, a note or the file's
> `description` has at most 4,000 characters, and a name at most 200. **Export** checks the
> number and the lengths, but not the 1 MB, so very long queries and notes can make a file too big
> to import. A copy of more than 1,000,000 characters does not paste: the panel says the clipboard
> holds no patterns.

</details>

---

## Word highlights

A highlight marks words by hand, in a color, without making a pattern: a request ID you are
following, or a device address.

1. Select words in a line of the log, the Analyze or Search list, or the message in the
   **Selected line** panel: double-click a word, or drag across several.
2. Right-click → **Highlight** → a color.

The log, the Analyze and Search lists and the **Selected line** panel then show those words in
that color, with an outline, in any case, also as part of a longer word. A highlight counts
nothing and never alerts: it only marks. A tab that comes back after a restart keeps its
highlights.

- **Change or remove one:** select words inside it, right-click → **Highlight**, then another
  color, **Remove highlight**, or **Clear all highlights** (this tab's, with **Undo**; also
  **Edit → Clear all highlights**).
- **Make it a pattern:** **Highlight → Make a pattern…** opens a new pattern's card with the words
  filled in, in the highlight's color. Once you save it, the pattern takes the highlight's place.

---

## When a pattern cannot run

A pattern that cannot run shows a warning sign in place of its count, or beside it if it stopped
on a live capture's new lines. Point at the sign to see why; the pattern's card says so too. The
usual reasons:

- its query has a mistake, uses `in:` or `has:note`, or names a pattern the tab does not have
  (`pattern:"Boot"`);
- it names itself, the patterns it names are nested more than 8 deep, or they add up to more than
  2,000 terms;
- a regular expression in it needed too many steps on some line.

A query with a mistake is not run until you fix it. A regular expression that needed too many steps
is tried again each time you switch another pattern, and as a live capture's lines arrive, and
each try takes time. Switch that pattern off until you fix it.
