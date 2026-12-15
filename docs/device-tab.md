# The device tab

An Android device's own tab is where you look at the device itself, and change it, beside its
log: what it is and how it was built, its properties, its files, what happened before you
connected, and its shell. You can turn on verbose logging for one tag on a head unit, edit a config file on
it, or find why it rebooted overnight, without typing an adb command.

The tab has four pages: **Overview**, **Properties**, **Files** and **History**. Its shell is on
the **Terminal** page of the dock under it. Opening a page only reads from the device. Anything
that changes the device first shows a card over the tab, saying what will happen, except what you type in the
shell and [the log buffer size](#the-devices-log-buffer-size).

<p align="center">
<img src="../images/device.png" alt="A device's own tab: its Overview" width="100%">
</p>

To open it, choose **Device → Open device tab**, or right-click a Live tab's title → **Open device
tab**. Each device has one tab, under the name you gave it, or its model. A device connected both
over USB and over Wi-Fi counts as two. A Linux or QNX unit reached over SSH has a tab of its own
too: see [SSH units](ssh-units.md).

| To | See |
|---|---|
| Change a property, such as a tag's log level | [Turn on verbose logging for a tag](#turn-on-verbose-logging-for-a-tag) |
| See what the device is, and copy it | [Overview](#overview) |
| Read, set or restore properties; keep sets of them | [Properties](#properties) · [Presets](#presets) |
| Copy, open, edit, push, rename or delete files | [Files](#files) · [Changing files](#changing-files) |
| Find why it rebooted, or what crashed before you connected | [History](#history) |
| Get a bug report | [Take a bug report](#take-a-bug-report) |
| Make it root, permissive, or its partitions writable, and undo that; reboot it | [Engineering and Reboot](#engineering-and-reboot) |
| Restart, stop or dump the process a log line came from | [A line's process](#a-lines-process) |
| Type commands on it | [The device's shell](#the-devices-shell) |
| Keep more of its log on the device | [The device's log buffer size](#the-devices-log-buffer-size) |

---

## Turn on verbose logging for a tag

Say a head unit's `MyService` writes only warnings and errors, and you need its debug and verbose
lines too. Android sets each tag's log level with a property, `log.tag.MyService`; the level `V`
(verbose) lets every level through.

1. Press <kbd>Ctrl+Shift+P</kbd>, type `set a property` and press <kbd>Enter</kbd>. With several
   devices connected, pick the device. Its tab opens on **Properties**, with the **Set a
   property** card over it.
2. In **Name**, type `log.tag.MyService`; the card offers the device's own names as you type.
   **Current** shows its value now, or says it is not set on the device.
3. In **Value**, type `V`. The card says how long it lasts: *Your value lasts until the device
   restarts, then it's back to its default.* Click **Set**.
4. The app sets it and reads it back. A message at the bottom right says *Set log.tag.MyService to
   “V”*, with **Undo** (<kbd>Ctrl+Z</kbd>). On a Live tab capturing the device, a row marks the
   change: `set log.tag.MyService to “V” (was “W”) · 10:32:05`, or `(new)` if it had no value.

To keep the level after a restart too, set `persist.log.tag.MyService` the same way. To go back
later, right-click its row in **Properties** → **Restore to “W”…**. To set the same values again
after each flash, keep them as a [preset](#presets).

---

## Overview

The tab opens on **Overview**. How the device is connected, such as over USB or over Wi-Fi, is
under its name at the top. A row the device reports no value for is left out:

| Card | Shows |
|---|---|
| **Device** | Made by, model, device, kind, CPU and serial |
| **Build** | The Android version, build type, build, flavor, security patch, build date and fingerprint |
| **This&nbsp;boot** | The boot reason, adb as root and SELinux, the kernel, how long it has been up, whether its clock matches this PC's, and when all this was read |
| **Engineering** | On a userdebug or eng build only, second after **Device**. adb as root and SELinux are then here instead of under **This boot**. See [Engineering and Reboot](#engineering-and-reboot) |

**When the device's clock is 2 seconds or more off this PC's,** the **Device clock** row under
**This boot** says by how much.
The device writes its own clock's time on each log line, so its lines are that much ahead of or
behind this PC's clock. A different time zone counts too.

**Copy build summary**, at the top of the tab, copies up to six plain lines: the name you gave the
device, its maker, model and **serial number**; Android and its build; the fingerprint; the CPU,
kernel and kind; and the boot reason, root and SELinux. Nothing in it is masked.

---

## Properties

**Properties** lists the properties adb may read on the device. If it has more than the app
reads, the count says how many were not read. Type in its field (<kbd>Ctrl+F</kbd>) to narrow the
list by name or value. Click a row to read its whole value under the table; drag the handle above the value to
give it more room.

A running service's row (`init.svc.…`) has **Restart service *name*…** and **Stop service
*name*…** on its right-click, and a stopped one's **Start service *name*…**. adbd's row has neither. They need a userdebug
or eng build, and adb as root or `su` on the device; without them they are greyed, saying why.

### Setting properties

Select a row and press <kbd>Enter</kbd> (or right-click → **Set value…**, or double-click). Up to
50 rows at once take one value. To set a property by its name, listed
or not, click the **Add property** button (**+**): it opens the **Set a property** card, as in
[Turn on verbose logging for a tag](#turn-on-verbose-logging-for-a-tag).

The card shows each property's **Current** value and the one you type, and says how long yours lasts:
until a restart, across restarts for a `persist.` property, or from the next start for a
`next_boot.` one. It does not send a value over 91 bytes (Android's limit), and when you set
several rows or apply a preset, it leaves out read-only `ro.` properties. With only `ro.` rows
selected, **Set value…** is greyed.

When you click **Set**, the app sets the properties the card sends, and reads each one back to
check it. When all of them were set, the message has
**Undo** (<kbd>Ctrl+Z</kbd>), which shows its own card first. Otherwise a card lists what happened
to each.

**Restore**, on a row's right-click, goes back to the value from before you set it: **Restore to
“W”…**, or **Restore N properties…** for several rows. **Restore** and **Undo** read the property first: if something else changed it since, they leave it and say
so. If something else changes a property after you set it, its row has no **Restore** until it
holds your value again. Android cannot remove a property, so one you added is set empty instead.

### Presets

A preset keeps a set of properties to set at once, such as *HU debug* right after a flash.

- To keep the values of the rows selected now, right-click → **Save as a preset…** (*Save 3 as a
  preset…* for three). A preset holds one line per property, so a property whose
  value has several lines is not put in it: the preset's card names it, under *Left out, a value of
  several lines*.
- To write one, click the **Presets** button on the **Properties** page → **New preset…**, and type
  or paste `name=value` lines. Lines as `getprop` prints them, `[name]: [value]`, work too.
- To apply one, pick it under **Presets**. A card shows each property's current and new value
  first.
- **Presets → Manage presets…** edits, deletes or imports them. **Export** in a preset's card saves
  it as a preset file, or as a batch, PowerShell or shell script that sets the values with no app
  open. For a PowerShell script, the message gives the command that runs it.

---

## Files

**Files** (also **Device → Files**) shows the device's folders, one at a time, with each item's
size, date, permissions and owner. It needs Android 7 or newer.

| To | Do |
|---|---|
| Go&nbsp;to&nbsp;a&nbsp;folder | Type or paste its path in the folder field (<kbd>Ctrl+L</kbd>), then <kbd>Enter</kbd>. A file's path opens the file |
| Open&nbsp;a&nbsp;folder | <kbd>Enter</kbd> or a double-click |
| Go&nbsp;up | <kbd>Backspace</kbd> or <kbd>Alt+Up</kbd> |
| Go&nbsp;back&nbsp;/&nbsp;forward | <kbd>Alt+Left</kbd> / <kbd>Alt+Right</kbd>, or the mouse's back and forward buttons |
| Find&nbsp;a&nbsp;name | **Search folder** <kbd>Ctrl+F</kbd> |
| Read&nbsp;it&nbsp;again | **Refresh** <kbd>F5</kbd>. The app reads it again by itself after you change something there, but not when something else does |
| Open&nbsp;a&nbsp;file&nbsp;as&nbsp;a&nbsp;log | <kbd>Enter</kbd> or a double-click opens it in a tab of its own, as the file was at that moment. To keep the file on this PC, use **Copy to PC…** |
| Copy&nbsp;to&nbsp;this&nbsp;PC | **Copy to PC…**: files, and folders whole. Characters Windows does not allow in a name become `_`, and a name already taken gets (2). A folder that could not be listed whole is not copied, and the message says so |

**When adb is not allowed into a folder,** such as `/data`, a card saying *Can't open /data* and
why takes the place of the list. If there are folders inside it that adb can open, such as
`/data/local/tmp`, the card lists them: click one to go there. On a userdebug or eng build, the
card also has **Restart as root**, after which adb can read the folder.

If a folder's list stops part-way, such as when the cable is pulled, its count says *list broke
off · Refresh to read again*.

### Changing files

Each of these shows a card before anything is written:

| Command | Does |
|---|---|
| **Edit…**&nbsp;<kbd>Ctrl+E</kbd> | Opens a UTF-8 text file of up to 4 MB in an editor tab. **Save to device** <kbd>Ctrl+S</kbd> writes your text into the file, so its owner, mode and SELinux label stay. The card shows what changed. A file adb cannot write opens read-only, saying why |
| **Push&nbsp;to&nbsp;device…**&nbsp;<kbd>Ctrl+U</kbd> | Copies files and folders from this PC into the folder shown. The card lists names that are already there, to **Replace** or **Skip**, and, when the device reports it, the room left. To push into a folder in the list, right-click it → **Push into *folder*…**, or drop files from Explorer on its row |
| **Delete…**&nbsp;<kbd>Del</kbd> | Deletes the selected files and folders. This cannot be undone: to keep a copy, use **Copy to PC…** first |
| **New&nbsp;folder…**&nbsp;<kbd>Ctrl+Shift+N</kbd>,&nbsp;**New&nbsp;file…** | Makes one in the folder shown; a new file opens in the editor |
| **Rename…**&nbsp;<kbd>F2</kbd> | Renames one file or folder, such as `audio_policy.xml` → `audio_policy.xml.orig` |

**In the editor,** the row above the text has **Find** (<kbd>Ctrl+F</kbd>) and **Go to line**
(<kbd>Ctrl+G</kbd>), and the **More** button (**⋯**) has **Reload from the device**, **Restore
original…**, **Save original to PC…** and **Copy path**.

- **Restore original…** puts back what the file held before your first save. It is also on the
  file's right-click in **Files**, also after the editor tab is closed, until you close the app.
- If the file changed on the device after you opened it, **Save to device** asks again before it
  writes over it. If the file is gone, the app asks, then makes a new one; its owner and label can
  then differ.

**Cancel** during a push says how many files went into place; the rest were not pushed.

<details>
<summary>Files the app uses on the device while it works</summary>

> **Push to device…** uses hidden `.flx-put-…` files beside the new ones and in `/data/local/tmp`.
> **Save to device** and **Restore original…** use a `.flx-edit-…` file there. A **Rename…** that
> only changes upper or lower case goes through a hidden `.flx-rename-…` name beside the file. If
> the cable is pulled or adb restarts part-way, the device removes them by itself, and a rename
> still ends renamed. If the device is switched off or restarts, some can stay on it: the message
> says where.
>
> If something else changed the file, or the device's build changed, the original that **Restore
> original…** puts back is what the file held after that.

</details>

---

## History

**History** shows what happened before you connected, without a bug report: a head unit that
rebooted overnight, an app that crashed in a run nobody watched. It is read when you first open
the page, then with **Refresh**.

| Part | Shows |
|---|---|
| **Previous&nbsp;boot** | When the device last rebooted and Android's reason, such as `reboot,shell` or `kernel_panic`. **Open its log** and **Open its kernel log** open what the device kept from before that reboot, in tabs. On a user build, that log holds only security events |
| **Crashes&nbsp;Android&nbsp;kept** | App crashes, ANRs, native crashes, system restarts and watchdog kills, newest first, each with its time, its process and one line saying what happened. Each boot is a row too, so a crash just under one happened before that reboot. **Search crashes** <kbd>Ctrl+F</kbd> narrows the list. <kbd>Enter</kbd> opens a crash's whole text in a tab; <kbd>Ctrl+C</kbd> copies the selected rows. **Show tombstone files** opens `/data/tombstones` on the **Files** page |

Android usually keeps about 3 days of crashes; the page lists up to 1,000. The device keeps the
previous boot's logs in its memory, so a power-off usually loses them. The page says so when
nothing was kept. On a userdebug or eng build, **Persistent logging** keeps them across restarts:
see [Engineering and Reboot](#engineering-and-reboot).

---

## Take a bug report

**Take bug report**, at the top of the device tab, asks where to save it (Downloads the first
time), whether to open it once it is copied, and whether to delete the device's copy once it is on
this PC. All three are remembered, so next time <kbd>Enter</kbd> on the card is enough. It needs
Android 7 or newer.

A **Bug report** tab then shows how long it has taken, with a percentage if the device reports one,
and then the copy to this PC. With **Open it once it's copied** ticked, the report then opens as
its tabs. If the device is already making another bug report, **Wait, then take it** waits for
that one, then takes yours.

---

## Engineering and Reboot

On a userdebug or eng build, the **Engineering** card on **Overview** has a row for each of these
the app could read: what it is, its state, and the button that changes it.

| Row | Button |
|---|---|
| **adb&nbsp;as&nbsp;root** | **Restart as root** or **Restart without root** |
| **SELinux** | **Set permissive** (until the device restarts) or **Set enforcing** |
| **Persistent&nbsp;logging** | **Turn on** keeps each boot's logs on the device, across restarts. **Turn off** stops it; its card can also delete the logs kept so far |
| **System&nbsp;partitions** | **Remount** makes `/system`, `/vendor` and the others writable. It needs an unlocked bootloader; if the device says it is locked, the button is greyed, saying so. **Make read-only again…** undoes it |

A state's dot is yellow while the row differs from a normal production build:
adb as root, SELinux permissive or disabled, persistent logging on, or the partitions writable.

Each button opens a card saying what will happen before anything is sent. While a change runs,
its button shows a turning mark, and the tab's other buttons that change the device are greyed,
saying *A change is running on this device*. The **Command palette** (<kbd>Ctrl+Shift+P</kbd>)
offers the same actions.

**The first Remount needs a restart,** and then **Remount** again, before the partitions are
writable: until then the row says *Remount again after a restart*, and its button is **Restart
now…**. After each later restart, press **Remount** again; the card says whether a restart is
needed.

**Make read-only again… also waits for a restart,** and that restart deletes every change made to
the partitions since the remount. Until then the row says *Changes deleted at the next restart*.
To keep a changed file, copy it to this PC first (**Copy to PC…** on the **Files** page).

**Reboot**, at the top of the tab, on every build, offers **Reboot…**, **Reboot to bootloader…**
and **Reboot to recovery…**, each after a card.

<details>
<summary>A build that starts SELinux permissive</summary>

> On a build that starts SELinux permissive at each boot, the cards say so: there **Set
> enforcing** lasts until the device restarts.

</details>

---

## A line's process

On an Android Live tab with its device connected, right-click a line that has a process number and
a known process name → **Process 1842** (the line's process number). It holds **Restart this line's
service…**, **Stop this line's service…**, **Force stop this line's app…**, **Stop this line's
process…** and **Dump stacks of this line's process…**. It is greyed if that process has ended.

When you pick one, the app looks at the process first, and each item shows a card before it acts:

| The process is | It takes |
|---|---|
| A service | **Restart** or **Stop** the service |
| An app | **Force stop** |
| Anything else | **Stop process** |
| Any of them | **Dump stacks**, which pauses the process briefly while it is read |

If the item does not fit the process, the status line says why, such as *Nothing restarted: process
2104 isn't a service's*. adbd's process takes only **Dump stacks**. **Force stop** works on every
build; the others need a userdebug or eng build, and adb as root or `su` on the device. Once the
app has found the device has neither, they are greyed, saying why.

---

## The device's shell

The device's own shell is on the **Terminal** page of the dock under the device tab: **View →
Dock pages → Terminal** (<kbd>Ctrl+Shift+U</kbd>). It is a full terminal: the shell's own line
editing and <kbd>Tab</kbd> work, and so do full-screen programs such as `top`.

- **Paste to the device** and **Copy** are on its right-click menu. A pasted line waits for your
  <kbd>Enter</kbd>. Of several lines, each but the last runs as it arrives. More than 1,000 lines
  or 256 KiB is not pasted.
- On the **Files** page, right-click → **Open terminal here** goes to that folder in the shell. In
  the shell, select a path and right-click → **Show in Files**.
- When the shell ends (`exit`, or the device gone), the Terminal says why, with **Reconnect** for
  a new one.

Switching tabs keeps the shell. Closing the device tab ends it, and so does closing the dock while
that tab is in front.

---

## The device's log buffer size

A device keeps its log in buffers of a fixed size, and writes over the oldest lines. A capture
that starts late, or comes back after the cable was pulled, can find fewer of them.

**Preferences → General → Set the device's log buffer size** (off by default; 16M unless you pick
another size) sets the size of the buffers the tab reads, as `adb logcat -G` does. Once it is on,
the app sets it by itself:

| It is set | It is not set |
|---|---|
| When a tab's capture first starts, when you start it yourself or pick another buffer, and after the device reboots | When a capture resumes by itself after the cable was pulled, with no reboot |
