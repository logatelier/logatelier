# Your data

Logs hold private things: addresses, account names, serial numbers, keys. LogAtelier keeps your
logs on this PC. It uploads nothing and has no telemetry. A line leaves the app only through
something you do or switch on, such as copying, saving or exporting it (the ones easy to miss are
in [What leaves your PC](#what-leaves-your-pc)).

So before you share a log or a few lines, two things help:

- **Copy as → Redacted** copies lines with the private values it recognises replaced by a mark,
  such as `<IP_1>` for an address.
- **File → Make a copy to share…** copies a saved `.zip` or `.7z`, by default without your notes,
  Summary, observations and device actions (the rows the app adds when you use it to change
  something on a device). It does not mask anything in the lines.

Nothing masks a whole saved log, and Redacted does not find every private value, so read what you
send. This page says what each one does, what else can leave the app, what the app changes on a
device, and what it keeps on this PC.

| To | See |
|---|---|
| Send some lines without their private values | [Share lines](#share-lines) · [What Redacted masks](#what-redacted-masks) |
| Send a saved log | [What a saved file holds](#what-a-saved-file-holds) |
| Know what can leave this PC | [What leaves your PC](#what-leaves-your-pc) |
| Know what the app changes on a device | [What changes on your device](#what-changes-on-your-device) |
| Know what the app keeps, or remove it | [What stays on your PC](#what-stays-on-your-pc) |
| Move your settings to another PC | [Moving your settings](#moving-your-settings) |

---

## Share lines

Say a line shows a fault, and you want to paste it into a bug report.

1. Select the lines in the log.
2. Right-click → **Copy as → Redacted** (also **Edit → Copy as → Redacted**; for every bookmarked
   line, **Edit → Copy bookmarked lines as → Redacted**). The lines are copied as written, with
   each private value Redacted recognises replaced by a mark that says what was there:

   | The line | Copied as Redacted |
   |---|---|
   | `Connected to 192.168.1.20 as user@example.com` | `Connected to <IP_1> as <EMAIL_1>` |
   | `Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIn0.c2ln` | `Authorization: Bearer <TOKEN_1>` |
   | `login password=hunter2` | `login password=<SECRET_1>` |

3. Paste it, and read it before you send it.

> [!WARNING]
> **Redacted does not find every private value.** It knows certain forms only, and the same
> value written another way stays readable: `password=hunter2` is masked, but `pass=hunter2` and
> `password hunter2` are not. It never looks for people's and account names, Bluetooth device
> names or other free text. Read the whole copy before you share it. Only **Redacted** masks
> anything: Copy, the other **Copy as** forms (the notes forms too), **Save**, **Save as**,
> **Export** and **Record** do not, nor does the device tab's **Copy build summary**, which holds
> the device's serial number.

---

## What Redacted masks

- **Where it looks:** in an Android log, only the message and the tag; in a DLT log, only the
  payload. The time, process numbers, level and DLT IDs stay as written. In a plain text file,
  and in a line the app cannot split into columns, it looks at the whole line.
- **The marks:** in one copy, a value found twice in the same form gets the same mark both
  times, such as `<IP_1>`. Each copy numbers its marks from 1 again, and the app does not keep
  which value each mark stood for.
- **The clipboard:** the masking runs on this PC, and only the finished copy goes on the
  clipboard, never the lines as they were. If Windows' clipboard history is on
  (<kbd>Win+V</kbd> opens it), a copy you made earlier without **Redacted** stays there until you
  clear it.
- **Your devices' names:** the serials, host names and logins of the devices, consoles and bug
  reports open or listed as you copy are masked too, in the forms listed below.
- **Never looked for:** people's and account names, Bluetooth device names, other free text,
  look-alike characters, and a value split over two lines.

<details>
<summary>Every form Redacted masks</summary>
<p></p>

> **Only the forms below are masked.** The same value written another way stays readable, so
> treat any form that is not listed as not masked.
>
> | Kind | Masked when written like |
> |---|---|
> | IPv4&nbsp;address | `192.0.2.10:5555`, `wlan0_192.0.2.10` (after a network interface's name) |
> | IPv6&nbsp;address | `2001:db8::9`, `fdcc:abcd::beef:cafe` |
> | MAC&nbsp;address | `0a:1b:2c:3d:4e:5f`, `0A-1B-2C-3D-4E-5F` |
> | Email&nbsp;address | `user@example.com`, `café@exemple.fr` (letters in any language) |
> | Login&nbsp;in&nbsp;a&nbsp;URL | `https://user:pw12@example.com/`, `redis://:pw12@example.com/` (no user) |
> | Login&nbsp;token | `Bearer AbCd1234efgh`, `Authorization: Basic dXNlcjpwdw==`, `bearer=AbCd1234efgh5678` (16 characters or more), a three-part JWT |
> | Password&nbsp;or&nbsp;key | After `password` (`password1` too), `passwd`, `passphrase`, `secret`, `api_key`, `client_secret`, `passcode`, `privateKey`, `psk` or `pwd`, with `=` or `:`, and joined names such as `mPassword=`, `secretKey=` and `WIFIPassword=`. After `pin` and `otp`, 4 to 8 digits |
> | Token&nbsp;by&nbsp;name | `token=`, `access_token=`, `FCMToken=` or `session_token=` with a value like `abcdefgh12345678`: 16 characters or more, with letters and digits |
> | Cookie | `Cookie: sid=abc; theme=x` |
> | IMEI&nbsp;or&nbsp;MEID | `imei=490154203237518`, `imei[0]=…`, `IMEI1: …`, `device_imei=…` |
> | Phone&nbsp;number | `phoneNumber=+14155550100`, `phoneNumber=(415) 555-0100`, `tel:+1-415-555-0100` |
> | Location | `lat=12.345678 lon=-98.765432`, `lng=98.765432`, `geo:12.345678,98.765432`, with four decimals or more, and Android's `Location[gps 12.3,45.6` |
> | A&nbsp;car's&nbsp;VIN | `VIN: 1HGCM82633A004352`, `car_vin=1HGCM82633A004352`, in capitals |
> | Wi&#8209;Fi&nbsp;name | `SSID: "HomeWifi"`, `"HomeWifi"WPA_PSK`, in quotes |
> | Private&nbsp;key | From its `BEGIN` line to its `END` line, and its rows in a copy that starts inside the key |
>
> **A password is masked only up to a space, comma, semicolon or `&` in it, and a URL's
> password only up to an `@` in it.** The rest stays readable, as in `password=<SECRET_1> def`,
> so look past each mark too.
>
> **Your devices' serials, host names and logins** count when the device, console or bug report
> is open or listed as you copy. For an SSH unit you added, only its address as you typed it
> counts: its login and host, or its `Host` name. The host name and user the unit itself
> reports, and the `HostName` and `User` your ssh config gives it, are not looked for.
>
> - A serial is masked where it stands on its own. Not masked: an emulator's
>   (`emulator-5554`), one shorter than four characters, or one inside a word.
> - A host name with a dot, dash or digit is masked where it stands on its own. A plain one,
>   such as `car`, is masked only in forms such as `pi@car`, `car:22` and `ssh car`.
> - A login is masked only in forms such as `root@…` and `user=root`. It stays in
>   `session opened for user root`.
>
> For any other device, a serial is masked only after `serialno` or a property such as
> `ro.serialno`, not after `serial=` or `serialNumber:`.
>
> **A device over Wi-Fi:** its address, such as `192.168.1.20:5555`, is always masked as an IP
> address (`<IP_1>:5555`), listed or not. Its own serial number is not in that address, so the
> serial counts only once the app has read the device since it started: a Live tab capturing from it, its device tab, or an item you picked for it. It then
> counts while adb lists the device or one of its tabs is open, also after the device is
> unplugged. Once neither holds, it is masked only after `serialno`. Where adb's name for the
> device holds the serial, such as `adb-ZX1G22ABCD-a1B2c3._adb-tls-connect._tcp`, the serial
> counts as soon as the device is listed.

</details>

---

## What a saved file holds

A `.zip` or `.7z` the app saves (**Save**, **Save as**, **Export**, **Record**, and dropped lines
kept on disk) can hold, beside the log:

- the log's package names (Android);
- your notes on its lines, signed with the name in **Preferences → General → Your name (for
  notes)**, if you set one;
- your Summary, except with filtered or selected lines, exported spans, or dropped lines kept on
  disk;
- your observations;
- your device actions: the rows the app adds to a Live tab when you use the app to change
  something on the device it captures, such as `set log.tag.Wifi to “V” (was “D”) · 10:32:05`, files pushed or deleted, or a
  reboot you asked for;
- in a recording, when the device dropped off and came back;
- after **Export spans**, the spans with their pairs and patterns, and a table of them. Both name
  the log file they are from, but not a Live tab's device or a console's address.

**To send it without what is yours,** choose **File → Make a copy to share…**. Its card lists
what the file holds of yours: what is ticked is left out of the copy, and everything starts
ticked. A copy always keeps the lines as they are, and an export's spans, with their pairs, their
patterns and the name of the log file they are from, if any. See
[Make a copy to share](bookmarks-notes-sharing.md#make-a-copy-to-share).

**Filtered or selected lines, or exported spans,** saved as a `.zip` or `.7z`, still hold what
goes with their lines: each note on at least one of them, the package names of the processes
that wrote them, and the observations and device actions from the file's first line to its last
(with **Export spans**, from the first line to the last of each stretch), also those on lines a
filter hides between them. To send it without your notes, observations and device actions, make
a copy of it with **File → Make a copy to share…**, as for any `.zip` or `.7z` the app saved; the
package names stay. To send the lines alone, save a **Log only** `.txt`, or export one span as
**A .log**.

**A file's name can say where the log is from.** The file's name, and the names of the files
inside it, can include the log's name. **Save**, **Save as** and **Export** from a Live tab
suggest a name that starts with the device's model. If the model is not known, it is the serial
number, which over Wi-Fi is the device's address. When the device is not connected, it can be the
name you gave it. From a network console, it is the address. If you open that file and export
its spans, they name that file too. Rename the file before you send it if that matters.

**The other formats hold nothing of yours.** A **Log only** `.txt`, `.json`, `.csv` or `.html`
has the log's lines and what the app reads from them, but none of your notes, observations or
device actions. Like every saved file, they mask nothing.

---

## What leaves your PC

Opening a log file contacts no device. The app connects only to the devices you use it with:

- **A serial console**, on a COM port, or over the network from a console server, such as
  ser2net, at the address you enter. A console server passes the console on as plain text, as the
  serial cable does, so use one on a network you trust, such as your lab's.
- **A Linux or QNX unit** you add, over SSH, through Windows' own OpenSSH.
- **Android devices**, through adb's server, once something needs a device: a Live tab that
  captures, **Start capture**, **New live session**, a **Device** menu item or a device tab. With
  only log files or stopped tabs open, the app does not contact it. That server is the one on this
  PC, unless you have set adb itself to use one on another computer. How the app starts it: see
  [Connect a device](live-capture.md#connect-a-device).

A web page opens only when you click a link to it, such as **Help → User guide**, and it opens in
your default browser.

Besides copying, saving and exporting, three ways lines leave the app are easy to miss:

- **Copying whole lines copies hidden columns too:** the clipboard gets each line as written, not
  only the columns you see.
- **A pattern's Notify** hands the line, the pattern's name and the tab's name to Windows for a
  desktop notification, and **Alert when a device drops off or comes back** hands it the
  device's name.
- **Record** and **Keep dropped lines on disk** keep writing lines by themselves while they are
  on. If their folder is on another computer, such as a network share, the lines are stored there.

---

## What changes on your device

**By itself, the app only reads from a device:**

- **On an Android device you are working with**, such as a Live tab capturing from it (as its
  capture starts), its device tab, or an item you pick for it from the **Device** menu or a
  line's **Process** menu: its properties, whether adb runs as root, SELinux's mode, whether `su`
  is there, its mounts, boot, up time, clock and log buffer sizes. It reads them again each time
  the device comes back. A device that is only plugged in is not read.
- **While a Live tab captures from an Android device:** its log, its running processes about once
  a second, and its `events` log for processes that start and end.
- **On an SSH unit whose tab is open:** its details, each time it connects. It also reconnects by
  itself after a drop.

A Live tab you left capturing starts again by itself when its device is ready, also after the app
restarts. A tab you stopped asks its device nothing until you press **Start capture**, also when
**Reopen closed tab** or **New live session like this one** brings it back. On a new install, the
first Live tab waits for **Start capture** too. Opening a device's Overview, Properties, Files or
History page only reads from it too.

**Two things can change a device or a board without a step of their own:**

- **Opening a serial port** raises the signals ticked under **On while open** on the port's card:
  DTR and RTS, both ticked by default (RTS is greyed with RTS/CTS flow control). Some boards
  restart when these change: untick them for such a board. Even then, opening the port may still
  pulse them. **The app opens the port by itself** when it starts, if that console's tab is still
  open from last time and was connected, connecting or waiting for its port, and when a port the
  tab is waiting for comes back. Changing an open port's speed or other line settings closes it
  and opens it again.
- **Set the device's log buffer size**, off by default, changes the size as captures start, once
  it is on. A settings file you import cannot change it.

**Everything else starts with something you do.** Many of these show a card first, saying what
will happen. What you type in a shell or a console goes straight to it:

| Where | What |
|---|---|
| Live&nbsp;tab | **Clear device log…** |
| Files | **Save to device**, **Restore original**, **Push to device…** (or files dropped on the list), **Delete…**, **New folder…**, **New file…**, **Rename…** |
| Properties | **Set value…**, adding a property, applying a preset, **Restore** and **Undo**; on a service's row, **Start service**, **Restart service** and **Stop service** |
| The&nbsp;device&nbsp;tab | **Take bug report** (Android keeps a copy of each bug report on the device; to remove it, tick **Delete the device's copy once it's on this PC** on the card, which keeps your last choice), **Engineering** (also **Restart as root** on the Files page) and **Reboot** |
| A&nbsp;line's&nbsp;process | **Restart service**, **Stop service**, **Force stop**, **Stop process**; **Dump stacks** pauses the process briefly while it is read |
| Over&nbsp;Wi&#8209;Fi | Pairing |
| A&nbsp;device's&nbsp;shell | Opening its **Terminal** starts a shell; then, what you type |
| A&nbsp;serial&nbsp;console | What you type and **Send break**. Once you switch on **Tab asks the board for names** for its port or address, also <kbd>Tab</kbd> in the command line (and, after a list that was cut short, typing on), which can send commands before you press **Enter**, even to a bootloader or a board that has restarted by itself. See [Tab completion](serial-consoles.md#tab-completion) |

The app adds no lines of its own to a device's log. The device may log what you do, and commands
you run can write to its log.

---

## What stays on your PC

Most of what the app keeps is in `%LOCALAPPDATA%\LogAtelier\LogAtelier` and under the registry
key `HKCU\Software\LogAtelier`:

- Your settings and saved work, such as queries, patterns, the Library, span pairs, decoders and
  presets.
- What you used: open and closed tabs, recent files, histories, device names, SSH units, serial
  ports and console addresses with their settings, and the last folders used.
- The notes and observations on a log that is not a `.zip` or `.7z` the app saved, never written
  beside the log or into it, until you remove them (**Preferences → Memory & storage → Notes kept
  on this PC** and **Observations kept on this PC**). A `.zip` or `.7z` the app saved usually
  keeps them inside it instead.
- A log's bookmarks and package names. The app keeps these for up to 2,000 logs; a log with notes
  or observations is never dropped. New lines at the end of the file, as a log that is still
  being written gets, keep them; if the lines already there change, they are lost.
- Caches, so files open faster, until you clear them or they pass their limit. Two of them hold
  whole copies of logs you opened. See [Caches on disk](app-memory-storage.md#caches-on-disk).
- Working copies of device files and bug report sections you opened, stacks you dumped, and the
  crash texts and previous boot's logs the device tab's **History** page read. Each is deleted at
  a later start, once no tab uses it.
- The 10 newest failure reports, and how long each step took in the last 10 starts that were slow
  (3 seconds or more).

**Passwords:**

- **SSH:** a password or key passphrase you type for a unit is kept in memory at most until the
  app closes. So is anything else you type at a prompt that ends in `password:`, such as a code
  asked for as `One-time password:`. The app does not save them.
- **Serial console:** before you type a secret on the command line, switch on **Hide what's
  typed**. The line hides what you type by itself only when the board's prompt has a word such as
  `password` or `token`, and it can miss one, such as `Unlock:`, `Passwd:` or `API key:`. Typed
  while not hidden, it shows and stays in that tab's history in memory. See
  [The command line](serial-consoles.md#the-command-line).
- **What the board prints back is in the log.** If the board echoes a password you type, the
  echo is a line like any other: **Hide what's typed** hides only the command line.

To remove the app's data, see **Removing LogAtelier** in the
[README](../README.md#removing-logatelier). The files you saved, recorded or kept elsewhere stay
until you delete them.

<details>
<summary>What the app keeps elsewhere, and its two timing reports</summary>
<p></p>

> - While a tab is open, a live capture's or console's lines, and index data (not the text) for
>   what is added to a file still being written, go into files in Windows' temporary folder.
>   Windows deletes them when the tab closes or the app ends, even if the app crashes. After a
>   power cut or a Windows crash they can stay. The app removes leftover lines when a Live or
>   console tab next opens after that restart, but not the index data.
> - For its taskbar menu, the app gives Windows the names and full paths of up to 10 recent
>   files.
> - When you accept a unit's key, OpenSSH normally keeps it with the unit's address in its
>   known-hosts file, usually `known_hosts` in your `.ssh` folder. **Use the new key** has
>   `ssh-keygen` take the old one out there. It keeps the file from before as `.old`.
> - Saving or exporting first writes to files beside the new one, with `.exporting` in their
>   names. A crash can leave them there, with lines in them.
> - An empty file in a *LogAtelier* folder in Windows' temporary folder makes sure only one copy
>   of the app runs, so a log you double-click while the app is open opens in its window. It
>   holds nothing and stays after the app closes.
> - Recordings, and dropped lines kept on disk, go to the folders you chose. While one is
>   written, its lines are in a working folder beside it, which a crash can leave there.
> - If you switched on Explorer's **Open with**, its entries are elsewhere in the registry.
> - If you start the app with `--trace-steps`: how long each step took in that run, such as each
>   filter and each search, with line counts, in a `LogAtelier-steps-….txt` file. It holds no
>   query, file name or log line, and stays until you delete it.
> - **Record pauses**, in the command box, writes a `LogAtelier-pauses-….txt` file: when the app
>   paused, what it was doing then, the names of the files and modules it opened meanwhile, such
>   as a log's, and facts about this PC, such as your Windows version and its number of
>   processors. It stays until you delete it.
> - Both files go in the app's data folder.

</details>

---

## Moving your settings

**Preferences → Advanced → Move your settings → Export…** writes how the app looks and works to a
`.json` file. **Import…** reads it on another PC, or after a reinstall. The file holds only the
settings you have set, of these: the theme, accent and level colors, text size, row density and
colors, the columns and their order, the dock's pages, line numbers, word wrap and other display
switches, and how logs are saved, exported and recorded. Each one is checked as it is written and
as it is read, so the file holds no text you wrote, and one from someone else brings in none of
theirs.

**A settings file is not a backup of your saved work.** Your queries, patterns, decoders, span
pairs and property presets are never in it, and an import never changes them. Move each kind
with its own **Export…**: a saved query's, **Library → Export…** for a tab's patterns, **Export
yours…** in **File → Manage decoders…**, and **Pair → Export pairs…**. A property preset goes
one at a time: on a device's **Properties** page, **Presets → Manage presets…**, **Edit…**, then
**Export → Preset file (.txt)**; **Import…** on the **Manage presets** card reads it back.

**Import… asks nothing first, has no Undo, and does not list what it changes.** Each setting in
the file takes the place of yours at once; the ones it does not hold stay as they are. Before you
import a file, use **Export…** to save yours.

<details>
<summary>What Import… and Export… say, and what they never change</summary>
<p></p>

> What **Import…** says, when it does not simply import:
>
> - **Some settings were left out**: it took the others. The ones left out are not settings this
>   build of the app can take.
> - **Nothing to import**: none of its settings can be taken, and nothing changes.
> - **That isn't a settings file**: it is not one, or a different build of the app saved it in
>   another form. Nothing changes.
> - **Couldn't read that file**: it is not a settings file at all, such as a `.toml` or a file over
>   1 MB. Nothing changes.
> - A patterns, span pairs or older decoders file: it says where to import that file instead.
>
> **Export…** says **Nothing to export** when you have not set any of the settings it would hold.
>
> **Some things an import never changes**, and **Export…** leaves them out: your saved work; this
> PC's own settings, such as the programs and folders the app uses, devices, SSH units, serial
> ports and console servers, recent files, queries and searches, your name, and the window and its
> tabs; how something was last left, such as a panel's size; the cache limits; and these, which
> act by themselves:
>
> - the Live tabs' **Keep at most**, **Clear the view when capture starts** and **Keep dropped
>   lines on disk**;
> - **Set the device's log buffer size**, and the size;
> - the box on the **Take bug report** card that deletes the device's copy;
> - **Alert when a device drops off or comes back** and **Keep the PC from sleeping while
>   capturing**;
> - the questions you ticked *Don't ask again* for.

</details>
