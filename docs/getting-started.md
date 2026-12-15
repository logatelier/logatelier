# Getting started

This page takes you from a fresh install to your first log. If you have not installed
LogAtelier yet, see [Installation](../README.md#installation).

The first time you run LogAtelier, it shows a start screen:

| If you have | Select | Read more |
|---|---|---|
| A log file | **Open files…** | [Open a log](#open-a-log) |
| An Android device | **Start capture** | [Capture a device's log](#capture-a-devices-log) |
| A device with a serial console | **New serial session…** | [Open a serial console](#open-a-serial-console) |

---

## Open a log

Drag the file onto the LogAtelier window, or press <kbd>Ctrl+O</kbd> and choose it. You can
also right-click a log in Explorer and choose **Open with → LogAtelier** (first switch
this on in LogAtelier: **File → Preferences… → General**).

- **A `.zip` or `.7z` file with several logs** first shows a list of the files in it. Tick the
  ones you want, then select **Open**.
- **An Android bug report** opens as a group of tabs, such as its main log, event log and kernel
  log.
- **A log you opened before** is listed in **File → Open recent**.

Any other text file opens too, as plain lines that you can filter and search.
[What opens](opening-logs.md#what-opens) lists every kind of log that LogAtelier can read.

---

## Capture a device's log

1. On the Android device, turn on **USB debugging**. It is in the **Developer options** of the
   device's settings.
2. Connect the device to your PC with a USB cable. If the device asks whether to allow USB
   debugging, tap **Allow**.
3. In LogAtelier, select **Start capture** on the start screen. If you are already reading a log,
   choose **File → New live session** instead.

LogAtelier then shows the device's log, and adds each new line as the device writes it. To stop
capturing, press <kbd>F5</kbd>, or the stop button at the left of the query bar. Press <kbd>F5</kbd>
again to start capturing again.

**Starting the capture again clears the lines already in the tab.** Press <kbd>Ctrl+Z</kbd> while
the message *N lines cleared* shows to bring them back. To keep them for good, save them first
with <kbd>Ctrl+S</kbd>, or press **Record** (<kbd>F9</kbd>) to write every line to a file as it
comes. If you close the tab or LogAtelier before the lines are saved, it asks first.

**No log yet?** The start screen says what is missing. When you have fixed it, the log starts.

| The start screen says | What to do |
|---|---|
| **adb not found** | LogAtelier needs `adb`, a free tool from Google, to reach Android devices. If you do not have it, select **Get platform-tools**, download the version for Windows and extract it. Then select **Locate adb…** and choose `adb.exe` |
| **No&nbsp;device&nbsp;connected** | Check that the cable is plugged in and USB debugging is on. To connect without a cable, select **Connect over Wi-Fi…** |
| **Allow&nbsp;USB&nbsp;debugging** | Unlock the device, and tap **Allow** on its screen |
| **Device&nbsp;disconnected** | Connect the device again |

**More than one device?** Choose **File → New live session** for each one. LogAtelier asks which
device you want, and gives it a tab of its own.

---

## Open a serial console

> [!WARNING]
> Connecting to a serial port restarts some devices. To avoid this, untick the **DTR** and **RTS**
> boxes before you select **Connect**. A few devices restart anyway.

1. Choose **File → New serial session…**.
2. Choose the port your device is on, such as **COM5**, and its speed. The speed LogAtelier
   suggests, 115200, is a common one.
3. Select **Connect**.

What the device prints appears as a log. Type your commands to it in the terminal below the log.

If you close LogAtelier while a console is connected, it connects again the next time you start
LogAtelier. To prevent this, select **Disconnect** first.

[Serial consoles](serial-consoles.md) explains the settings, and how to connect through a console
server on your network.

---

## The window

<p align="center">
<img src="../images/main-dark.png" alt="The main window with an Android log, the Patterns, Selected line and Line notes panels on the right" width="100%">
</p>

| Part | What it is for |
|---|---|
| **Query bar**, above the log | Type what you want to see, and only those lines stay |
| **The log**, in the middle | Click a line to select it. Right-click it to see what you can do with it |
| **Patterns**, at the right | Your saved searches. Tick one to color its lines in the log. The **Analyze** page below the log lists them all |
| **Selected line**, below Patterns | Every detail of the line you selected |
| **Line notes**, below Selected line | Your notes on the line you selected. It opens when you write one |
| **Dock**, at the bottom left | Opens the pages below the log, such as Search, Analyze and Bookmarks |
| **+**, at the top right | Opens another log, device or serial console in a new tab |
| **Search commands, tabs, queries…**, at the top | Finds a command, an open tab or a query you used before, as you type |

---

## Find the lines you need

Type in the query bar to see only some of the lines:

| To see only | Type |
|---|---|
| Errors, in an Android or DLT log | `level:error` |
| One app, in an Android log | `package:com.example.app` |
| One application, in a DLT log | `apid:NAVI` |
| Lines with certain words, in any log | The words, such as `connection lost` |

You do not have to know the name: right-click a line from that app or application → **Filter**,
and pick its package, tag or APID. Clear the query bar to see every line again. Press
<kbd>F1</kbd> in it to see everything else you can type.

To search without hiding any lines:

| To | Press |
|---|---|
| Find a word | <kbd>Ctrl+F</kbd>, then type the word |
| List every line with a word | <kbd>Ctrl+Shift+F</kbd>, then type the word and press <kbd>Enter</kbd> |
| Go to the next warning, error or crash | <kbd>F8</kbd> |

---

## Keep what you found

| To | Press |
|---|---|
| Bookmark the line you selected | <kbd>Ctrl+F2</kbd>. <kbd>F2</kbd> goes to the next bookmark |
| Write a note on it | <kbd>Ctrl+Shift+N</kbd> |
| Add an observation: what happened at a moment, such as when you pressed a button on the device | <kbd>Ctrl+M</kbd>. Your words show as a row of their own, never in the log itself |
| Write down what you found in the whole log | <kbd>Ctrl+Shift+O</kbd> opens the Notes page. Type in its **Summary** |
| Save a log you captured | <kbd>Ctrl+S</kbd>. The `.zip` it suggests keeps your notes with the log |

[Bookmarks, notes and sharing](bookmarks-notes-sharing.md) explains each of these.

A saved `.zip` holds your notes and observations as well as the log. To keep them to yourself,
send a copy without them: choose **File → Make a copy to share…**.
[What a saved file holds](your-data.md#what-a-saved-file-holds) lists everything a `.zip` or `.7z`
can hold.

---

## Where to go next

- [The query language](query-language.md): everything you can type to filter the log, search it
  and make patterns.
- [Patterns](patterns-analyze-library.md): save a search once, and use it in any log.
- [Keyboard shortcuts](keyboard-shortcuts.md): every key, by what it does.
- [Capturing an issue on a device](capturing-an-issue.md): what to set up before you reproduce an
  issue, and what to collect and send after.

To change the theme, the size of the log's text and more, choose **File → Preferences…** (<kbd>Ctrl+,</kbd>).
