# Memory and performance

While you capture an Android device's log, the **Memory** and **Performance** pages of the dock
(the pages under the log) chart the device's memory and CPU, and up to five of its apps or
processes, beside what its log says. For example, if a media app's memory climbed for an hour
before the system killed it, you would see the climb there.

Both pages only read from the device, and change nothing on it. They start when you press
**Start sampling**.

<p align="center">
<img src="../images/performance.png" alt="The Performance page sampling a device's CPU, with two processes watched" width="100%">
</p>

| To | See |
|---|---|
| Follow one app's memory through a test | [Watch an app's memory](#watch-an-apps-memory) |
| Choose which apps or processes to follow | [Watching processes](#watching-processes) |
| Start, stop, or read more or less often | [Sampling a device](#sampling-a-device) |
| Read the memory charts, system kills and memory reports | [The Memory page](#the-memory-page) |
| Read the CPU charts, app starts and frame skips | [The Performance page](#the-performance-page) |
| Look at a moment, zoom, or save the charts' data | [Charts and Excel](#charts-and-excel) |

---

## Watch an app's memory

Say a head unit's media app, `com.example.player`, seems to get slower during a long test.

1. Start capturing the head unit's log in a Live tab (see [Live capture](live-capture.md)).
2. Open the **Memory** page under the log: click its gauge icon on the dock's row, or choose
   **View → Dock pages → Memory**. It says *Nothing is read from this device until you start*.
3. Click **Start sampling**. From now on the page reads the device every 5 seconds, and each
   read adds a point to its charts.
4. Click **Watch…**, type `player`, and click `com.example.player` in the list. It gets a row in
   the list at the left of the page. Click that row: its view shows its memory in RAM and its
   threads, a card *Its N MB in RAM, by kind*, and *Its events*.
5. Run the test. To look at one moment, click it on a chart: the cards under the charts show the
   values then, and the kills and low-memory reports since the read before.
6. If the system killed the app, its chart has a cross at that moment, and *Its events* says who
   killed it, such as *killed by lmkd*.

To keep the numbers, click the **Save to Excel** button (an export icon) at the right of the
dock's row. To follow its CPU too, open the **Performance** page (the pulse icon) and press its
own **Start sampling**: each page samples on its own.

---

## Sampling a device

**View → Dock pages → Memory** and **View → Dock pages → Performance** are pages of the dock under
a Live tab of an Android device. Each page has its own **Start sampling** and **Stop sampling**.

- **Start sampling** reads the device every 5 seconds, until **Stop sampling** or until the
  capture stops. **Read every** picks 5 s, 10 s, 30 s, 1 min or 5 min instead.
- Sampling reads from `/proc` and `/sys` on the device, its clock and its log; it changes
  nothing there.
- If the device goes away and comes back, sampling resumes by itself; the charts mark where
  it came back from a reboot. To sample another device, open its Live tab's page and press
  **Start sampling** there.

---

## The Memory page

| Chart | Shows |
|---|---|
| **Available** | The kernel's own estimate of the memory apps can use (`MemAvailable`) |
| **Swap&nbsp;in&nbsp;use** | Memory swapped out, if the device has swap |
| **Kernel&nbsp;stacks** | Memory the kernel keeps for threads' stacks, if the device reports it |

**The cards under the charts** show the values at the newest read, or at a moment you clicked,
with the kills and low-memory reports since the read before. A car's sleep shows as an *asleep*
band.

**System kills**, a row in the list at the left, lists the process kills the device's log names,
for memory or another reason. It needs Android 8 or newer.

- To go to a kill's line in the log, click the row, then double-click the kill or press
  <kbd>Enter</kbd>.
- The kill marks under the charts open this list at those kills.
- The list's title line says which kills it can find: some are only in the events buffer, which
  a capture reads only if you chose it.

**A watched process's chart has a cross** where a kill in the device's log names it, whether it is
an app, a service or another process. *Its events* says who killed it.

A process that ended with no kill logged, such as after a crash, has no cross: *Its events* says
*pid N no longer running, no kill logged*.

**A watched process's view** has these buttons:

- **Details…** shows the device's own memory report for it (`dumpsys meminfo`). **New report**
  asks for a fresh one while you sample, and **Copy** takes its text.
- **Details: off** can ask for a report for each watched process every 5, 10, 30 or 60 minutes
  while you sample, until **Stop sampling**.
- **Stop watching** stops watching it.

---

## The Performance page

| Chart | Shows |
|---|---|
| **CPU&nbsp;busy** | How busy the CPU is, 0–100% of all cores, with a fainter line for each core. Waiting for storage or other I/O does not count as busy |
| **CPU&nbsp;speed** | A line for each group of cores the device clocks together, if the device reports real speeds. If not, the page says so |

CPU busy is worked out between two reads, so its first value comes with the second read, and
again after a reboot or a jump of the device's clock.

Marks under the charts come from the device's log:

- **App starts:** the app starts the device logs, with the time it logs for each. A watched
  process's view has only its own app's. The app reads the form Android 10 and later use.
- **Frame skips:** on the **Device** view, the times Android logged an app skipping 30 frames
  or more (the device can set another number). The row shows only when there were some.

Click a mark to keep the read that reports it, with its values in the cards.

---

## Watching processes

**Watch…**, on either page while the tab captures, lists the device's processes by name.

- Type to narrow the list, then click a name to watch it. Click it again to stop.
- By keyboard: <kbd>Enter</kbd> in the name field watches the first match; <kbd>↓</kbd> goes
  into the list, where <kbd>Enter</kbd> on a name watches it or stops.

You can watch up to five names. Each gets a row in the list at the left; click it for its view:
its memory on **Memory**, its CPU on **Performance**.

If the device runs a name as more than one process, the Watch list says how many, such as
*2 processes*, and watching the name follows them all. On a car's head unit, for example, an app
that runs for two users at once gets a row for each user.

A service that an app runs in a process of its own has a name of its own, such as
`com.example.player:remote`. Watch it too to follow its memory and see if it is killed.

---

## Charts and Excel

- **Point at a chart** for its values at that moment. **Click** to keep the moment nearest it,
  with its values in the cards; the cards' **×**, or <kbd>Esc</kbd> (not while **System kills**
  is shown), lets it go.
- **Drag across a chart** to zoom every chart of the page to that stretch. A double-click goes
  back one step, and the **×** on the chip shows the whole run again.
- **Grey stripes** across the charts mark a stretch of more than two reads' time with no read.
  Where there is room, they say how long, such as *no samples, 40 s*. A car's sleep shows as its
  *asleep* band instead, and a reboot as a solid grey line, *rebooted*.
- **A dotted line** marks where the device's clock jumped, other than at a reboot.
- The times on the charts are the device's own. **Sampling since** is this PC's time.

**Save to Excel**, the export icon at the right of the dock's row, writes the reads of the
device and the watched processes to an `.xlsx` workbook, processes you stopped watching too. It
is greyed until something was read. It goes on if you switch tabs or close the page or the tab; a
message says how far it is, with **Cancel**.

**The workbook holds more than your watched processes:**

- Saved from the Memory page: the process kills, for any process, and the **Details** reports.
- Saved from the Performance page: the app starts and frame skips, for any app.

The kills, app starts and frame skips can be from before you pressed **Start sampling**, as far
back as the device's log goes, and come with their log lines. The suggested file name has the
device's **serial number** (over Wi-Fi, usually its address). Nothing in it is masked.
