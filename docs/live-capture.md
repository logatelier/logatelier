# Live capture

A live capture shows an Android device's log as the device writes it, in a **Live** tab.
[Getting started](getting-started.md#capture-a-devices-log) takes you through your first capture.
This page shows the rest.

| To | See |
|---|---|
| Connect over USB or Wi-Fi, or several devices | [Connect a device](#connect-a-device) |
| Stop, pause and follow the newest lines | [Start, stop and pause](#start-stop-and-pause) |
| Read another of the device's logs | [Choose which log](#choose-which-log) |
| Clear the lines | [Clear the lines](#clear-the-lines) |
| Know what happens when the device is unplugged or restarts | [When the device goes away](#when-the-device-goes-away) |
| Keep every line in a file | [Record to a file](#record-to-a-file) |
| Capture for hours | [How many lines a tab keeps](#how-many-lines-a-tab-keeps) · [Unattended runs](#unattended-runs) |

---

## Connect a device

**Over USB:** turn on **USB debugging** in the device's **Developer options**, and connect it with
a cable. If the device asks whether to allow USB debugging, tap **Allow**. Then select **Start
capture** on the start screen, or choose **File → New live session** (<kbd>Ctrl+T</kbd>).

**Over Wi-Fi:** the device needs Android 11 or later, with **Wireless debugging** on in its
**Developer options**.

1. Choose **Device → Add device → Over Wi-Fi…**, or select **Connect over Wi-Fi…** on the start
   screen. A card shows the steps.
2. **Pair:** select **Show QR code**, and on the device, under **Wireless debugging**, choose
   **Pair device with QR code** and scan it. Or choose **Pair device with pairing code** on the
   device, type the address and the six-digit code it shows, and select **Pair**.
3. The device then usually connects by itself. If it does not, type the address and port shown on
   the device's **Wireless debugging** screen in the **Connect** step, and select **Connect**.

To fill in an address without typing it, select **Scan**: it lists the devices on your network
that offer wireless debugging. Double-click one to use it.

**More than one device:** choose **File → New live session** for each one. LogAtelier asks which
device you want, and gives it a tab of its own.

LogAtelier needs `adb`, a free tool from Google, to reach Android devices. It uses the adb server
that is already running, such as one that another tool started, and never stops it. If none is
running, LogAtelier starts one the first time you need a device. If another tool stops the
server, such as with `adb kill-server`, LogAtelier starts it again within a few seconds, and each
Live tab goes on as after an unplugged cable. While you only read log files,
it does not start adb. If LogAtelier cannot find adb, the start screen says so, and
[No log yet?](getting-started.md#capture-a-devices-log) says what to do.

---

## Start, stop and pause

The buttons are at the left of the query bar:

| Button | Key | What it does |
|---|---|---|
| **Start&nbsp;/&nbsp;Stop** | <kbd>F5</kbd> | Starts or stops capturing. Stopping also ends a recording |
| **Pause** | <kbd>Ctrl+Shift+Space</kbd> | Holds the view still, while the lines keep coming in. **Resume** shows them |
| **Auto&#8209;scroll** | | On by default: keeps the newest line in view. Scrolling up turns it off, and <kbd>Ctrl+End</kbd> turns it on again. In a narrow window, this button moves into the **More actions** menu: the **⋯** button at the right end of the row above the log |
| **Record** | <kbd>F9</kbd> | Writes every line to a file as it comes. See [Record to a file](#record-to-a-file) |

To read older lines while the capture goes on, scroll up, or press <kbd>↑</kbd> or
<kbd>PgUp</kbd>. The view then stays where you are, and a count at the foot of the log, such as
**37 new lines**, says how many new lines the filter shows. Click the count, or press
<kbd>Ctrl+End</kbd>, to go back to the newest line and follow it again.

**Starting the capture again clears the lines in the tab.** Press <kbd>Ctrl+Z</kbd> while the
message *N lines cleared* is shown to bring them back. To keep the lines every time, switch off
**Preferences → General → Clear the view when capture starts**. The tab then keeps its lines,
and a line **-- capture restarted --** marks where the new capture begins. A line the tab already
has does not come twice.

A Live tab numbers its lines from 1, and from 1 again after you clear it. <kbd>Ctrl+Z</kbd> after a
clear gives the lines their numbers back. So a line number you
wrote down finds the same line later, with **Go → Go to line…** (<kbd>Ctrl+G</kbd>), as long as
you have not cleared the tab since, and the tab still has that line.

---

## Choose which log

An Android device keeps several logs, called buffers. A Live tab reads `default` by default: the
main, system and crash logs, and on most userdebug and eng builds the kernel log too. To read
another, select the **More actions** button (**⋯**, at the right end of the row above the log),
then **Buffer**:

`default` · `main` · `system` · `crash` · `events` · `radio` · `kernel` · `all`

A new Live tab reads the buffer you chose last. If you choose `kernel` and no line comes within 5
seconds, the tab says *No kernel lines yet*, and why: Android fills that buffer only on userdebug
and eng builds.

> [!WARNING]
> Choosing another buffer clears the tab's lines, and they cannot be brought back, unless you
> switched off **Clear the view when capture starts**. It also ends a recording. To keep what you
> have, right-click the tab → **New live session like this one** first, and choose the buffer in
> the new tab: it reads the same device, with this tab's query, patterns and span pairs.

---

## Clear the lines

| To | Choose | To undo |
|---|---|---|
| Clear the tab's lines. The device keeps its log | **Session&nbsp;→&nbsp;Clear&nbsp;view**&nbsp;<kbd>Ctrl+L</kbd> | Press <kbd>Ctrl+Z</kbd> while the message *N lines cleared* is shown |
| Clear the device's own log, and the tab's lines | **More actions** (**⋯**) **→ Clear device log…**, then confirm | <kbd>Ctrl+Z</kbd> brings back the tab's lines. The device's log cannot be brought back |

Clearing shows *N lines cleared*, with **Undo**, in the log's bottom-right corner. The lines come
back with their bookmarks and notes. Undo works until that message goes, or until the tab reaches
its line limit. If you clear again, the new message replaces it, and its **Undo** brings back only
the lines of that clear: the earlier ones are gone.

---

## When the device goes away

When the device is unplugged or drops off the network, the tab keeps its lines. A line marks
where the capture stopped, and a banner says *… disconnected. Waiting for it…*. As soon as the
device is back, the tab resumes capturing by itself.

To look for the device right away, without waiting, select **Reconnect** in the banner. For a
device over Wi-Fi, **Reconnect** also connects to it again.

When the device comes back:

| If the device | The tab shows |
|---|---|
| Did not restart, such as after the cable was pulled out | The lines from where the capture stopped, including those the device wrote meanwhile, as long as its log still holds them (see the last row). No line comes twice |
| Restarted | A line such as **device rebooted · away 38 s · reboot,shell** (the reason only if Android gave one), then the new log from its start |
| Had lost some lines meanwhile, because its log filled up or was cleared | A line such as **the device no longer had the lines after 10:02:12 · it sent from 10:09:30**, then the lines it still had |

To lose fewer lines while the device is away, give its log more room: **Preferences → General →
Set the device's log buffer size**. See
[The device's log buffer size](device-tab.md#the-devices-log-buffer-size).

---

## Record to a file

To keep every line that arrives, choose **Session → Record…** (<kbd>F9</kbd>) and choose a file.
LogAtelier writes each line to it as it comes, also the lines the filter hides, and while the view
is paused too. The **Record** button stays red while it records.

To stop recording, press <kbd>F9</kbd> again. The message then says how many lines the file
holds, with **Show in folder**. Stopping the capture, choosing another buffer and closing the tab
also stop the recording. To read the recording, open it with **File → Open files…**.

The lines that were in the tab before you started recording are not in the recording. To keep those too,
first save them with **File → Save…** (<kbd>Ctrl+S</kbd>).

- A recording is a `.zip` or a `.7z` file. **Preferences → General → Record as** chooses which
  format the file window offers first.
- A long recording is kept as parts inside the one file, a new part about every 1,000,000 lines.
  To change this, or choose **Don't split**, use **Preferences → General → Split recordings and
  exports every**.
- If LogAtelier closes in the middle of a recording, such as in a crash, it offers to **Finish**
  the recording the next time it starts. After a power cut or a Windows crash, the last lines can
  be missing.

---

## How many lines a tab keeps

A Live tab keeps 2,000,000 lines by default. To change this, choose **Session → Keep at most**,
or **Preferences → General**, from 200,000 to 10,000,000 lines.

When the tab reaches its limit, a banner says **Over the line limit · … more lines held**. Until you choose, the tab
keeps up to a million lines more. Past that, it drops the oldest lines, and the banner says
**Older lines are being dropped**. In the banner:

- **Keep more** raises the limit, or opens the setting that keeps the dropped lines on disk
  (below).
- **×** lets the oldest lines go. The banner does not come back in that tab.

While you record, or keep the dropped lines on disk, there is no banner: the tab lets its oldest
lines go at its limit. If the line you selected is dropped, the **Selected line** panel says
*That line was trimmed.*

To keep the lines that the limit drops, choose **Session → Keep dropped lines on disk…**, or
switch on **Preferences → General → Keep dropped lines on disk**, and choose a folder in **Save them in**. Each Live tab and serial console then writes them to a
file of its own in that folder, named `trimmed_` with the date and time. The file is ready when
you close the tab or switch the setting off; open it with **File → Open files…**. The lines you clear are not kept.
To read the dropped lines while the tab stays open, switch the setting off and on again. That
finishes the file of every Live tab and serial console, and each starts a new one for the lines
dropped from then on.
If a file cannot be written, LogAtelier stops, and a card says *Stopped keeping dropped lines*.

While the view is paused, the tab drops no lines, even past its limit, up to 12,000,000 lines in
all. Past that, it drops the oldest.

---

## Unattended runs

For a device left capturing overnight, **Preferences → General → Unattended runs** has two
switches, both off by default:

- **Alert when a device drops off or comes back** shows a desktop notification when a device that
  a Live tab captures from, or a serial console, goes away or comes back. It waits 15 seconds
  before it says that a device has gone, so a device that comes back sooner, without restarting,
  is not announced. A restart is announced as soon as the device is back. A restart you started
  in LogAtelier is not announced as a drop.
- **Keep the PC from sleeping while capturing** keeps Windows from going to sleep by itself while
  a Live tab captures or waits for its device, or a serial console is connected or waits to
  connect. The screen still turns off and locks as set. Closing the lid or choosing **Sleep**
  still puts the PC to sleep, and on battery some laptops sleep anyway.

To be told when the line you are waiting for shows, such as a crash, give a pattern an alert: in
its card, **When it matches in Live** can notify you, play a sound or pause the capture. See
[Alerts](patterns-analyze-library.md#alerts).
