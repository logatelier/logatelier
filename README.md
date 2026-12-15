<p align="center">
  <img src="images/app_icon.svg" width="96" height="96" alt="">
</p>

<h1 align="center">LogAtelier</h1>

<p align="center">
  <b>A debugging workbench for Android™, automotive and embedded devices.</b>
</p>

<p align="center">
  Connect to a device, capture its logs, find what went wrong and try a fix,<br>
  all in one app.
</p>

<p align="center">
  <a href="https://github.com/logatelier/logatelier/releases/latest"><b>Download for Windows</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#installation">Installation</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#features">Features</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#privacy">Privacy</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="GUIDE.md">User guide</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-11-4c5563" alt="Windows 11">
  <img src="https://img.shields.io/badge/price-free-2ea44f" alt="Free">
  <img src="https://img.shields.io/badge/installer-not%20needed-4c5563" alt="No installer needed">
</p>

<p align="center">
  <img src="images/main-dark.png" alt="LogAtelier with an Android log: two patterns coloring network and error lines, and the selected line's details and note beside it"><br>
  <sub>An Android log</sub>
</p>

<p align="center">
  <img src="images/dlt-main.png" alt="LogAtelier with a DLT log from two vehicle ECUs: ECU, APID and CTID columns, two patterns, the selected message's fields and a note"><br>
  <sub>A DLT log</sub>
</p>

---

## Why LogAtelier

Debugging a device usually takes several programs: a terminal for the serial port, adb in a
command window, a DLT viewer, and a text editor for the logs. You switch between them all day.

An *atelier* is a workshop, with every tool within reach. LogAtelier puts those tools in one
window, and they work together. On a development device, for example, you can right-click an
error in the log and restart the service that wrote it.

| You want to | Usually | In LogAtelier |
|---|---|---|
| Watch only one app's warnings and errors | Search for its process number, which changes every time the app starts | Type `package:com.example.app level:warn` |
| Read a DLT file | Open a separate program, or convert the file to text | Open it, and type `apid:NAVI` to see one application |
| Use&nbsp;a&nbsp;board's&nbsp;serial&nbsp;console | Scroll back through a terminal window | Filter and search the console like any other log, and type commands below it |
| Try a changed file on a device | Type `adb push` commands | Drop the file into the device's folder |
| Follow one problem through several logs | Search each file separately | Put them in a tab group, and search them all at once |
| Look for the same problem in every log | Repeat the same searches each time | Save the search once as a pattern, and it colors those lines in any log |
| Know what a code in the log means | Look it up each time | See its meaning beside it, such as `stream type: 9 ‹TTS›` |

---

## Features

### Connect to your devices

<table>
<tr>
<td width="50%" valign="top">
<p><b>Android devices</b></p>
<p><img src="images/live.png" alt="A live capture from an Android car head unit" width="100%"></p>
<p>Connect over USB or Wi-Fi and see the device's log as it is written. If the device restarts,
LogAtelier waits for it, then adds the device's new log to the same tab.</p>
</td>
<td width="50%" valign="top">
<p><b>Serial consoles</b></p>
<p><img src="images/serial.png" alt="A QNX board's serial console, its terminal and command line" width="100%"></p>
<p>Connect to a board's serial port, or to a console server on your network. Each line gets the
time it arrived, and you can type commands in the terminal below the log.</p>
</td>
</tr>
</table>

You can also add **Linux and QNX devices over SSH**. This version shows their details, such as the
system they run and how long they have been on. It cannot read their logs or open a shell yet.

### Open the logs you already have

<table>
<tr>
<td width="50%" valign="top">
<p><b>DLT logs</b></p>
<p><img src="images/dlt.png" alt="A DLT log narrowed to one application with apid:TELE" width="100%"></p>
<p>Open a <code>.dlt</code> file directly, without converting it. Each message shows its ECU,
application and context in columns.</p>
<p>Not supported yet: recording DLT live from an ECU, DLT version 2 files, and FIBEX or ARXML
files.</p>
</td>
<td width="50%" valign="top">
<p><b>Other logs</b></p>
<p><img src="images/formats.png" alt="A kernel log read as dmesg, with View, Read as open" width="100%"></p>
<p>Android logs and bug reports, Linux kernel and QNX logs, plain text files, and logs inside
<code>.zip</code>, <code>.7z</code> and <code>.gz</code> files.</p>
</td>
</tr>
</table>

### Keep related logs together

When a problem is spread over several logs, you can work on them together:

- **Group their tabs** under one name, and fold the group when you do not need it. A bug
  report or an archive opens as a group by itself.
- **Search the whole group at once.** The results from every log are in one list, each
  log's lines under its tab's name.
- **Compare logs**, such as yesterday's test and today's, one above the other.
- **Combine files into a single tab** when one log is split over several files, and read them as
  one long log.

<p align="center">
  <img src="images/tab-groups.png" alt="Two tab groups, and one search over the three logs of the first: an Android log, a kernel log and a DLT log" width="100%">
</p>

### Analyze the logs

<table>
<tr>
<td width="50%" valign="top">
<p><b>Filter</b></p>
<p><img src="images/query.png" alt="The query language reference, opened with F1 under the query bar" width="100%"></p>
<p>Type what you want to see, such as <code>tag:Wifi level:error</code>, and only those lines
stay. Suggestions appear as you type, and <kbd>F1</kbd> shows everything you can ask for.</p>
</td>
<td width="50%" valign="top">
<p><b>Search</b></p>
<p><img src="images/search.png" alt="One search over every open tab: voltage in a car's log, folded to its row, and in its ECUs' DLT log" width="100%"></p>
<p>Search one log, a group of tabs, or every log you have open. The results are listed below the log, and
a double-click on one takes you to its line.</p>
</td>
</tr>
</table>

<div align="center">
<table>
<tr>
<td valign="top" align="left">
<p><b>Patterns</b></p>
<p><img src="images/patterns.png" alt="Five saved patterns on a car's day: their lines colored in the log, each one's count and chart, and Analyze listing what they found" width="100%"></p>
<p>Save the search for a problem you know as a pattern. Switch it on in any log, and it colors
the lines, counts them and charts when they happened. You can also share your patterns as
a single file.</p>
</td>
</tr>
<tr>
<td valign="top" align="left">
<p><b>Spans</b></p>
<p><img src="images/spans.png" alt="Spans: each drive of a car's day, how long it took and how it ended" width="100%"></p>
<p>Measure the time between two lines, such as the start and end of a test. LogAtelier lists
every test with its duration and highlights the slow ones. It can also mark a test as failed
when an error appears in it.</p>
</td>
</tr>
<tr>
<td valign="top" align="left">
<p><b>Decoded values</b></p>
<p><img src="images/decoded.png" alt="Labels after the values in a car's log, and a frame of raw bytes decoded, its fields listed in the Selected line panel" width="100%"></p>
<p>Turn codes into words. When a line says <code>Unknown stream type: 9</code>, LogAtelier can
show <code>Unknown stream type: 9 ‹TTS›</code>, without changing the log. Right-click a line and
choose <b>Decode a value…</b> to add your own.</p>
<p>It can also read whole messages of raw bytes. Describe your messages in a file, and
<code>01 FF 00 01 E2 40</code> becomes:</p>
<p><code>01 ‹Driver door: Open› FF ‹Passenger door: Not available› 00 01 E2 40 ‹Odometer: 123456›</code></p>
<p>See <a href="docs/decoded-values.md">how it works</a> and
<a href="docs/fieldbook_example.toml">an example file</a>.</p>
</td>
</tr>
</table>
</div>

### Work on the device

Open a device in its own tab, and work on it without leaving the app.

<div align="center">
<table>
<tr>
<td>
<img src="images/device.png" alt="A device's own tab: its Overview, what the device is and how it is connected" width="100%">
</td>
</tr>
</table>
</div>

On an Android device you can use:

| Tool | What it does |
|---|---|
| **Files** | Browse the device's files, edit text files, and copy files to and from your PC |
| **Shell** | Run commands on the device |
| **Properties** | View and change the device's system properties, and save presets to apply again after a flash |
| **Processes** | Right-click a line to stop the process that wrote it, restart it if it is a service, or dump its stack traces to see where it hangs |
| **History** | See why the device last restarted and the crashes it has recorded |
| **Bug report** | Take a bug report and open it, in one step |
| **Engineering** | On a development build: restart adb as root, change the SELinux mode, or make system partitions writable |

Some changes need a development build or root access. If your device does not allow one,
LogAtelier says so.

On a serial console, type your commands to the device in the terminal below its log.

### Watch memory and CPU

See how much memory and CPU an Android device uses, and up to five of its processes. The
numbers can be saved as an Excel file.

<div align="center">
<table>
<tr>
<td>
<img src="images/performance.png" alt="The Performance page sampling a device's CPU, with two processes watched" width="100%">
</td>
</tr>
</table>
</div>

### Keep and share what you found

<div align="center">
<table>
<tr>
<td valign="top" align="left">
<p><b>Bookmarks</b></p>
<p><img src="images/bookmarks.png" alt="Three bookmarked lines, listed on the Bookmarks page under the log" width="100%"></p>
<p>Mark the lines you want to come back to, and jump between them.</p>
</td>
</tr>
<tr>
<td valign="top" align="left">
<p><b>Notes and observations</b></p>
<p><img src="images/notes.png" alt="An observation in the log, a note on a line, and the Summary on the Notes page" width="100%"></p>
<p>Add a note to the lines that show what you found. Add an observation for a moment in the run,
such as when the engine started. Sum up the whole log in the Summary.</p>
</td>
</tr>
</table>
</div>

**Saving.** Save the log with its notes and observations as one `.zip` file, or export only the
lines your filter shows. You can also save it as an `.html` file, which anyone can open in their
browser without LogAtelier. Decoded values show there too.

You can also move a tab to a window of its own, choose a dark or a light theme, and press
<kbd>F11</kbd> to see only the log.

---

## Performance


Measured with a log of **9.9 million lines (1.27 GB)** on a 16-core desktop PC:

| What you do | Time |
|---|---|
| Start the app and open the log | **1.6 seconds** |
| Filter by level, tag or process | **0.01 seconds** |
| Filter by a word | **0.2 seconds** |
| Switch on ten patterns at once | **0.02 seconds** |

---

## Installation

1. Download **`LogAtelier-1.0.0-win64.zip`** (about 45 MB) from the
   [download page](https://github.com/logatelier/logatelier/releases/latest).
2. Extract it to a folder you will keep, such as `D:\Tools`. It makes a `LogAtelier` folder there.
3. Open the `LogAtelier` folder and run **`LogAtelier.exe`**. You do not need administrator rights.

> [!NOTE]
> If Windows shows a box the first time you run LogAtelier, select **More info**, then
> **Run anyway**. Windows does this for many new apps.

**Working with Android devices?** You also need `adb`, a free tool from Google. It is part of the
[Android platform tools](https://developer.android.com/tools/releases/platform-tools). If
LogAtelier does not find yours, select **Locate adb…** on the start screen and show it where
`adb.exe` is.

**Want to open logs from Explorer?** Switch on **Preferences → General → Offer this app in
Explorer's “Open with”**. You can then right-click a log and choose **Open with → LogAtelier**.

**Getting a newer version?** LogAtelier does not check for one, so look at the download page now
and then: **Help → About LogAtelier → Releases** opens it in your browser. Close the app, delete its folder, and extract the new version in the same place. Your
settings and notes are kept.

---

## First steps

| To do this | Do this |
|---|---|
| Open a log | Drag it onto the window, or press <kbd>Ctrl+O</kbd> |
| Watch an Android device | Connect it with USB debugging on, and press **Start capture** <kbd>F5</kbd> |
| Open a serial console | Choose **+ → New serial session…** and pick the port. Some devices restart when you connect: see [Opening a serial console](#opening-a-serial-console) |
| Show only errors | Type `level:error` in the query bar above the log. Clear the query bar to see every line again |
| Find a word | Press <kbd>Ctrl+F</kbd> |
| List every line with a word | Press <kbd>Ctrl+Shift+F</kbd> |
| Jump to the next warning, error or crash | Press <kbd>F8</kbd> |
| Bookmark a line | Press <kbd>Ctrl+F2</kbd>. <kbd>F2</kbd> takes you to the next bookmark |
| Save what you captured | Press <kbd>Ctrl+S</kbd> |
| Find any other command | Press <kbd>Ctrl+Shift+P</kbd> and type its name |

The [user guide](GUIDE.md) explains each of these, and lists the
[keyboard shortcuts](docs/keyboard-shortcuts.md).

### Opening a serial console

On some devices, opening the serial port restarts the device. To avoid this, untick **DTR** and
**RTS** when you choose the port. A few devices restart anyway.

If you close the app while a console is connected, it connects again the next time you start the
app. To prevent this, select **Disconnect** first.

---

## Privacy

- **Your logs stay on your PC.** LogAtelier does not upload them. There is no account, no
  usage tracking and no check for updates.
- **It never connects to the internet.** The only connections LogAtelier makes are to
  the devices you use, such as over USB, Wi-Fi or SSH.
- **SSH passwords are not saved.** LogAtelier forgets them when you close it.
- **You can hide private details in the log lines you share.** Right-click the lines and choose
  **Copy as → Redacted** to mask IP addresses, email addresses, passwords and more. It does not
  catch everything, so please read the copy before you send it.

[Your data](docs/your-data.md) in the user guide lists everything LogAtelier keeps on your PC.

---

## Removing LogAtelier

1. If you added it to Explorer's **Open with**, switch that off first in **Preferences →
   General**.
2. Close LogAtelier and delete its folder.
3. If you also want to delete what it remembers (your settings, patterns, bookmarks and notes),
   run this in PowerShell:

   ```powershell
   Remove-Item -Recurse -Force "$env:LOCALAPPDATA\LogAtelier", "$env:TEMP\LogAtelier", "HKCU:\Software\LogAtelier"
   ```

The logs you saved stay where they are.

---

## Good to know

- This version is for Windows, and is tested on Windows 11.
- It shows logs but does not edit them.

---

## Help

- **How do I…?** See the [user guide](GUIDE.md), or choose **Help → User guide** in the app.
- **Something went wrong on a device?** [Capturing an issue on a device](docs/capturing-an-issue.md) shows what
  to collect, so that whoever fixes it has what they need.
- **Found a problem in LogAtelier?** [Report it here](https://github.com/logatelier/logatelier/issues).
  Anyone can read what you post, so please do not include any customer, company or personal data.

---

## License

LogAtelier is free for any use, personal or commercial, under the
[Apache License 2.0](LICENSE). You may pass it on to others, as long as the license and the
[NOTICE](NOTICE) file stay with it. The source code is not public yet.

It includes components made by others, listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Parts of this app were written with the help of an AI tool.

<sub>The pictures show made-up logs from simulated devices.</sub>

<sub>Android is a trademark of Google LLC. LogAtelier is not affiliated with Google.</sub>
