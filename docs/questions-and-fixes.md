# Questions and fixes

When LogAtelier does not work as you expect, find what you see in the table. Each answer says why
it happens and what to do. Most answers start from a message the app shows; that message is in
*italics*.

| What you see | See |
|---|---|
| Windows warns the first time you start LogAtelier | [Windows warns before the first start](#windows-warns-before-the-first-start) |
| No log from a device: *adb&nbsp;not&nbsp;found*, *No&nbsp;device&nbsp;connected* or *Allow&nbsp;USB&nbsp;debugging* | [The device's log does not show](#the-devices-log-does-not-show) |
| The kernel log stays empty | [The kernel log is empty](#the-kernel-log-is-empty) |
| A gap in a Live tab's log after the device was away | [Lines are missing after a reconnect](#lines-are-missing-after-a-reconnect) |
| *Checking the device's file…* does not go away | [A save to the device never finishes](#a-save-to-the-device-never-finishes) |
| A serial console shows *Unreadable&nbsp;bytes* | [A serial console shows garbage](#a-serial-console-shows-garbage) |
| A serial port is busy | [The serial port is busy](#the-serial-port-is-busy) |
| An SSH unit does not connect | [An SSH unit will not connect](#an-ssh-unit-will-not-connect) |
| A log opens without its columns | [A file opens as plain text](#a-file-opens-as-plain-text) |
| An archive does not open | [An archive does not open](#an-archive-does-not-open) |
| A DLT log's times are an hour off | [DLT times differ by an hour](#dlt-times-differ-by-an-hour) |
| Your notes are missing from a file you sent | [My notes are not in the file I sent](#my-notes-are-not-in-the-file-i-sent) |
| A line you jump to is not shown | [A line I went to is not shown](#a-line-i-went-to-is-not-shown) |
| Find says *No&nbsp;hits*, but you see the words | [Find says "No hits", but the words are there](#find-says-no-hits-but-the-words-are-there) |
| A message says part of the app hit an error | [The app shows an error](#the-app-shows-an-error) |
| The app closed by itself | [The app closed unexpectedly](#the-app-closed-unexpectedly) |
| *LogAtelier&nbsp;can't&nbsp;start* | [LogAtelier can't start](#logatelier-cant-start) |
| You want to report a problem | [Reporting a problem](#reporting-a-problem) |

---

## Windows warns before the first start

The first time you start LogAtelier after downloading it, Windows may show **Windows protected your
PC**, its usual check for a new program from the internet. Select **More info**, then **Run
anyway**. Without an internet connection, the box says *SmartScreen can't be reached right now*
instead: select **Run**. Windows does not ask again for that copy; a new version can bring the
warning back.

If **Run anyway** is not there, the PC's settings do not allow it. On your own PC, this is usually
Windows' **Smart App Control** (Windows Security → App & browser control). It runs an app only when
Windows already knows it as safe. Windows does not know a new app such as LogAtelier, so Smart App
Control stops it.
Whether to switch it off is your choice. If someone else manages the PC's settings, ask them.

---

## The device's log does not show

LogAtelier looks for devices only when you ask it to. The Live tab, the tab that shows a device's
log as it comes, starts on *Capture from a device*.

1. Plug in the device with USB debugging on, and press **Start capture**.
2. The tab says *Looking for devices…* until `adb` answers. Then the log starts, or the tab shows
   one of these:

| The tab says | Do |
|---|---|
| *adb&nbsp;not&nbsp;found* | Show the app an `adb`, or download one: see below the table |
| *Allow&nbsp;USB&nbsp;debugging* | Unlock the device. It asks whether to allow USB debugging from this PC: tap **Allow**. The log starts by itself |
| *No&nbsp;device&nbsp;connected* | Check that USB debugging is on in the device's developer options, and try another cable: some USB cables carry only power, not data. For a device on your network, click **Connect over Wi-Fi…** |

**If the tab says *adb not found*,** the app found no `adb` on this PC and no adb server running.
`adb` comes with Android's platform-tools. On the tab:

- **Locate adb…** lets you choose an `adb.exe` you have, such as Android Studio's.
- **Get platform-tools** opens Android's download page.

To change it later: **File → Preferences… → General**, under **adb**.

**If another tool sees the device but LogAtelier does not,** the two are probably using different
adb servers. LogAtelier uses the adb server that is already running, such as Android Studio's,
and never stops it. Like `adb` itself, it looks for that server on port 5037, unless an
environment variable of adb's, such as `ANDROID_ADB_SERVER_PORT`, names another. If the other
tool runs with such a variable set, start LogAtelier with the same one.

You can open saved log files without `adb`. See also [Connect a device](live-capture.md#connect-a-device).

---

## The kernel log is empty

Android usually fills its `kernel` buffer only on userdebug and eng builds, so on other builds it
is usually empty. If no kernel line comes within 5 seconds, the tab says so. See
[Choose which log](live-capture.md#choose-which-log).

---

## Lines are missing after a reconnect

A device writes over its oldest lines once its log buffer is full. If it logged a lot while it was
disconnected, a line in the log marks the gap, such as **the device no longer had the lines after
10:02:12 · it sent from 10:09:30**.

A larger buffer keeps more lines from then on; lines already lost do not come back. Set it in
**Preferences → General → Set the device's log buffer size**. See
[The device's log buffer size](device-tab.md#the-devices-log-buffer-size).

---

## A save to the device never finishes

If the device stops answering while you save a file to it, the editor stays on a step of the save,
such as *Checking the device's file…*, **Save to device** stays greyed, and the wait does not end
by itself. Meanwhile, any other change to that device, such as a delete, a push or setting a
property, stops with *Another change is running on this device*.

Unplug the device, and the save ends:

- With *Couldn't save …* if nothing was written yet. The file on the device is unchanged, and your
  text stays in the editor. Plug the device back in and save again.
- With *… may be cut* if the app had started writing. **Restore original**, in the editor's
  **More** menu (**⋯**), writes back what the file held before your edits.

---

## A serial console shows garbage

When many bytes are not text, a banner says *Unreadable bytes*.

- On a serial port, the speed may not match the board's: use **Change speed…**, such as 115200
  instead of 9600.
- On a network console, the console server's port may be in telnet mode: use **Change address…**
  to enter its raw port instead.
- The port may also not be a text console at all.

See [The console's lines](serial-consoles.md#the-consoles-lines).

---

## The serial port is busy

The tab says the port is in use: another program, such as a terminal window, has it open. Close the
port in that program, then click **Try again**. The tab says the same if Windows refuses access to
the port.

---

## An SSH unit will not connect

The tab says what went wrong:

| The tab says | Check |
|---|---|
| *No unit answers at …* | The address and the network |
| *… refused the login* | The user name, the key or the password |
| *… answers, but no SSH server does* | That `sshd` runs on the unit |
| *This PC can't find …* | The name, or your ssh config |
| *… key has changed*, or *Not connected – its key wasn't accepted* | The unit's key: see below |

**When a unit's key has changed,** the app connects only after you choose **Use the new key** or
**Keep the old key**. A reflashed unit has a new key, but someone between your PC and the unit can
cause this too. If you did not reflash the unit, check with whoever runs it first.

**If the card says OpenSSH or its `ssh-keygen` is missing:** the app uses Windows' own OpenSSH
client, in `C:\Windows\System32\OpenSSH` on most PCs. With an OpenSSH older than 8.5, the app
cannot ask for a password, a passphrase, or whether to trust a new unit's key. See
[Logging in](ssh-units.md#logging-in).

**If the card names *the app's ssh helper*:** that is a small program that comes with
LogAtelier, beside its other files. When ssh needs to ask you something, such as the unit's password,
the helper shows the question in LogAtelier's window. It is missing or changed, so LogAtelier's folder is not complete: extract LogAtelier's `.zip` again
(see [Installation](../README.md#installation)).

---

## A file opens as plain text

The app did not recognise the log's format from its first lines, and a message says *Opened as plain
text*. Click its **Read as…**, or choose **View → Read as**, and pick the format: **Logcat**,
**Android Studio**, **Kernel (dmesg)**, **QNX slog2info** or **DLT**. See
[If a log was read the wrong way](opening-logs.md#if-a-log-was-read-the-wrong-way).

---

## An archive does not open

The message says why:

- Its logs are bigger than the **Unpacked bundles** limit: click **Change the limit…**, then
  **Open again**. See [Caches on disk](app-memory-storage.md#caches-on-disk).
- The archive is password-protected, damaged, or of a kind the app does not read.
- There is too little free disk space.

---

## DLT times differ by an hour

A binary `.dlt` stores each message's time in UTC. LogAtelier shows it in your PC's local time,
with one offset from UTC for the whole file: the offset your time zone had on the date the file
was last written. So messages from the other side of a daylight-saving change, such as those
stored before it in a file written after it, show an hour off. The times stored in the file are
right.

If the file's date changes, for example when a copy gets a new date, the offset can change with
it. **ECU time** is never moved. See [Times](dlt-logs.md#times).

---

## My notes are not in the file I sent

A **Log only** `.txt` holds the log's lines and no notes; the notes stay on your PC. To send your
notes with the log, save or export it as a `.zip` or `.7z`. An export of only filtered or selected
lines holds only the notes on those lines, and not the Summary. See
[Save, Save as and Export](bookmarks-notes-sharing.md#save-save-as-and-export).

---

## A line I went to is not shown

The app says why:

- **The filter hides it.** **Go to line…**, a click on a notch on the scrollbar, and opening a
  note on a hidden line offer to clear the filter. If you tick **Don't ask again** and choose
  **Clear filter**, it clears the filter without asking from then on; with **Cancel**, it asks
  again next time. **Preferences → Advanced → Show hidden prompts again** brings the question
  back. A click in a list, such as the **Bookmarks** page or **Search**, only says that the filter
  hides the line: clear the filter, or change the query so it shows the line.
- **The tab no longer holds it,** such as after a Live tab reached its line limit.
- **The log's format hides it,** such as the header lines of a logcat file in the long format:
  **Go to line…** goes to a line near it.

The filter never hides pinned lines or observations. When no line matches the filter, though, the
*No lines match* card in the middle of the log can cover observations behind it; its **Clear
filter** clears the filter.

---

## Find says "No hits", but the words are there

Find looks in the lines the filter shows, one column at a time, and not in columns you hid. So a
phrase that starts in the tag and continues into the message finds nothing. Find one part of it, or use the
**Search** page (<kbd>Ctrl+Shift+F</kbd>) with a query for both parts, such as
`tag:Car message:timeout`. See [Find in the log](find-search-spans.md#find-in-the-log).

---

## The app shows an error

When a part of the app fails, the app usually keeps working, and a message names the part, such as
*Spans hit an error*, with **Copy details**: a short report to send with your bug report (see
[Reporting a problem](#reporting-a-problem)). If the same error happens again while the message is
still up, no second message shows.

---

## The app closed unexpectedly

The next start says so, with **Copy report**. Most tabs come back. A Live tab or a console comes
back empty, since its lines were only in the app's memory, and goes on capturing as before: see
[After a restart](tabs-windows.md#after-a-restart). If one of your tabs cannot come back, the
others do, and a message says it waits in **File → Reopen closed tab**.

> [!WARNING]
> **A console that was connected or connecting connects again by itself as the app starts, and that can restart
> its board.** Opening a serial port raises its DTR signal, unless it is unticked under **On while
> open**, and some boards restart when it changes. See
> [Connect to a board](serial-consoles.md#connect-to-a-board).

---

## LogAtelier can't start

If the app cannot open its window, a card says *LogAtelier can't start*, with the report under
**Show details** and **Copy details**. **Start without your tabs** opens the app with one stopped
Live tab, and your tabs wait in **Reopen closed tab**. **Quit** leaves them for the next start.

<details>
<summary>What a report holds</summary>

Every report holds the time, the versions of the app, Qt and Windows, and where in the app's code
it failed. A report from **Copy details** also holds the kind of error, for some kinds its own
words, how many tabs were open, and how much memory the app was using. Reports are built to leave
out log lines and your files' names, but read one before you send it. The 10 newest reports are
kept on your PC.

</details>

---

## Reporting a problem

Report a problem as a [GitHub issue](https://github.com/logatelier/logatelier/issues), with:

1. the steps you took;
2. what you saw;
3. the version: **Help → About LogAtelier**, then **Copy**. It copies the versions of the app, Qt,
   PySide6, Python, the engine and Windows, and how much memory the app uses and the PC has.

Anyone can read an issue and what is attached to it. To mask private values in lines you copy,
use **Copy as → Redacted**. It **does not find every private value**, so read the whole copy before
you paste it. See [What Redacted masks](your-data.md#what-redacted-masks).
