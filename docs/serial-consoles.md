# Serial consoles

LogAtelier opens a board's serial console in a tab of its own, from a COM port or from a console
server on the network: a QNX hypervisor, a U-Boot or Linux board, or an Android device's UART.
Unlike a terminal window, it keeps every line as a log you can filter and search: each line is
stamped with the time it arrived, and lines in a format the app knows, such as logcat, are read
into columns.

The tab has three parts:

- **The log,** at the top: every line the board sends, to read, filter and bookmark.
- **The terminal,** below it: the console as a terminal program shows it, with the prompt and
  full-screen programs such as `top`. Keys you type there go to the board at once.
- **The command line,** under the terminal: write a whole command while the board keeps printing,
  and send it with **Enter**.

<p align="center">
<img src="../images/serial-full.png" alt="A QNX board's serial console, its terminal and command line" width="100%">
</p>

| To | See |
|---|---|
| Connect to a board and send it a command | [Connect to a board](#connect-to-a-board) |
| Pick the port, speed, line settings or a console server | [Connection settings](#connection-settings) |
| Know how lines are read and saved | [The console's lines](#the-consoles-lines) |
| Know what happens when the cable or server goes | [When the connection goes](#when-the-connection-goes) |
| Type at the board, paste or send a break | [The terminal](#the-terminal) |
| Type a command, a password, or use earlier commands | [The command line](#the-command-line) |
| Let Tab ask the board's shell for names | [Tab completion](#tab-completion) |

---

## Connect to a board

Say a QNX board is on COM5 at 115200 baud.

1. Choose **File → New serial session…**, or the **+** beside the tabs → **New serial
   session…**.
2. Under **Serial port**, pick **COM5** and the speed **115200**. If this board restarts when a
   terminal opens its port, untick **DTR** and **RTS** under **On while open**: see the warning
   below.
3. Select **Connect**. The board's lines arrive in the log, each with its time, and the terminal
   below shows the console. If the board needs it, click in the terminal and press **Enter** for
   a prompt, or log in there.
4. Click the command line under the terminal, type a command such as `pidin`, and press
   **Enter**. Its answer shows in the terminal, and its lines join the log.
5. To finish, select **Disconnect** at the top of the tab.

> [!WARNING]
> **Opening a serial port can restart some boards.** A port's DTR and RTS signals go on as it
> opens, unless you untick them under **On while open**. A few boards restart even then.
>
> The app also opens the port by itself: when it starts, for a console tab you left connected,
> and when a port the tab is waiting for comes back. If the board must not restart the next time
> the app starts, press **Disconnect** or close the tab before you close the app.

---

## Connection settings

| Connection | Settings |
|---|---|
| **Serial&nbsp;port** | The port (COM5, for example) and the board's speed: 115200 8N1 unless you change it, 4,000,000 at most. **Change…** sets the data bits, parity and stop bits; **Flow control** is set on a row of its own. **On while open** has a box for **DTR** and one for **RTS**, both ticked unless you untick one; with RTS/CTS flow control the RTS box is greyed |
| **Network&nbsp;(TCP)** | The host and port of a console server, such as ser2net |

**Enter sends** picks what the Enter key sends: CR, LF or CR LF. Each port's settings are
remembered, and the last console is offered first.

- **Changing an open port's speed or other line settings closes it and opens it again.** Picking
  another port in the port list at the top of the tab opens that one at once, even if the tab was
  disconnected. **New serial session…** for a port a tab already has goes to that tab, and opens
  the port again there if the settings differ or the tab is not connected.
- **Changing DTR or RTS on a connected console connects it again,** which can restart the board.
  The log says so, such as *now DTR off*. Each port keeps its own choice.
- **When the console disconnects,** on Windows the app turns both signals off, RTS first (with
  RTS/CTS flow control, DTR only). On Linux they stay as they were set.
- **A console server** passes the console on as plain text, as the serial cable does, so use one
  on a network you trust, such as your lab's.

---

## The console's lines

Every line from the board is stamped with the moment its first character arrived. Lines in these
formats are read into columns too, so a query can ask for their level or tag:

- logcat (`threadtime`, `time`, `brief`);
- kernel lines (`[   12.345678]`), with a level only where the line has its `<N>`;
- QNX `slog2info` (also with `-t`, `-s`, `-S` or `-f`, and while `-w` waits for new lines). With
  `-s`, a line whose code is 1 to 999 gets no level: the app cannot tell that code from a thread
  number. `-S` names each line's level.

Other lines are text with a time. A line still arriving, such as a bootloader's row of dots,
shows below the last row until it ends; while a filter is on or the tab is paused, it shows once
it ends.

**If the console sends many bytes that are not text,** a banner says so. On a serial port, check
that the speed matches the board's: **Change speed…** opens the settings, and connecting with a
new speed reopens the port, which can restart the board. On a network console, the console
server's port may be in telnet mode: **Change address…** lets you enter a raw port instead.

**Record** and **Keep dropped lines on disk** work as on a
[live capture](live-capture.md#record-to-a-file), and so does **File → Save…**. A saved console
log keeps each line's arrival time, so it opens again with its times and columns.

---

## When the connection goes

If the serial port is unplugged or the console server hangs up, the lines stay, and the tab
waits, and resumes when the connection is back. To try right away instead of waiting, press
**Reconnect**. What the board sent meanwhile is not there.

- **Another program holds the port,** such as another terminal window: the tab says so and stops
  trying until you press **Try again**.
- **A console server goes silent without hanging up,** such as when it loses power or its network
  cable: this is noticed within about 20 seconds. The tab says it *stopped answering* and waits
  for it in the same way. A server that is still there but quiet stays connected.
- **A board that only loses power,** with a USB adapter that stays plugged in, is not seen as
  unplugged.
- **Disconnect** while a connection is still being made stops it at once.

**When you open the app again,** each console tab you left open comes back, but empty: its
earlier lines are only in a recording or a file you saved. A console you had not disconnected
connects again by itself, also after a crash. One you had disconnected, or one waiting for **Try
again**, stays disconnected and shows a card, such as *COM5 is disconnected*, with **Connect**.

---

## The terminal

The terminal is a page in the panel below the log. A new console's tab opens with it showing;
**View → Dock pages → Terminal** (<kbd>Ctrl+Shift+U</kbd> or <kbd>Ctrl+`</kbd>) opens it, or moves
focus to it.

- **Click in the terminal to type there:** keys go to the board as you type, <kbd>Tab</kbd> too.
  The app keeps a few for itself, such as <kbd>Ctrl+Tab</kbd>, <kbd>F6</kbd>, <kbd>F11</kbd> and
  most keys with <kbd>Ctrl+Shift</kbd>.
- **A full-screen program** such as `top` shows in the terminal, and the log waits until it ends.
  If the board restarts while one runs, the log picks up by itself once the boot prints its first
  100 lines, usually within a second. The `reset` command brings the log back at once.
- <kbd>Ctrl+Shift+C</kbd> copies, and **Clear the terminal** (the trash icon) clears it.
- **It keeps the last 3,000 rows.** Scrolled back, what you read and what you selected stay put
  while the board goes on, until they are older than those 3,000.

The terminal's **More** button (**⋯**) opens a menu with:

- **Paste to the board** (<kbd>Ctrl+Shift+V</kbd>, also on the right-click):
  - One line goes onto the board's line and waits for your **Enter**, even if it was copied with
    its line end.
  - Several lines go into the command line, for you to read before **Enter** sends them. With the
    command line turned off, they are sent at once, and each runs as it arrives, except the last.
  - While **Hide what's typed** is on (see [The command line](#the-command-line)), several lines
    are not pasted.
  - Control characters other than tab and line ends are left out. More than 1,000 lines or
    256 KiB is not pasted, and the app says so.
- **Stop pasting**, also on the right-click, stops a paste at once. It counts the lines left
  while they go. <kbd>Ctrl+C</kbd> stops a paste too, then goes to the board.
- **Send break**, on a serial port. A port that cannot send one says so.
- **Clear earlier commands** forgets the commands that <kbd>↑</kbd> and <kbd>↓</kbd> offer in the
  command line.
- **Copy connection details** copies the port and its settings for a bug report, none of the
  board's output.

---

## The command line

Nothing you type in the command line goes to the board until you press **Enter**, which sends the
command whole. So you can write a command undisturbed while the board keeps printing. The one
exception is [Tab completion](#tab-completion): once you switch it on, <kbd>Tab</kbd> sends the
board a short question of its own to look up names, never your command. **Command line** in the terminal's **More** menu (**⋯**) turns it off or on.

| Key | Does |
|---|---|
| <kbd>Enter</kbd> | Sends the command |
| <kbd>↑</kbd>&nbsp;/&nbsp;<kbd>↓</kbd> | Earlier commands sent from this tab's command line; with something typed, those that start with it |
| <kbd>Esc</kbd> | Clears the line |
| <kbd>Ctrl+C</kbd> | Sends <kbd>Ctrl+C</kbd> to the board and clears the line, and stops the rest of a paste still going. With text selected in the line, it copies instead |

**A command never joins text left on the board's line.** If you typed in the terminal and did not
send it, or did not finish a pasted line, the app first clears the board's line with
<kbd>Ctrl+U</kbd>. That holds after a reconnect too, and for a new tab on the same port or
address. A full-screen program such as `top` gets the command without the <kbd>Ctrl+U</kbd>,
since there it is a key of its own.

**When the board asks for a password or another secret,** the line hides what you type and
keeps it out of its history. It knows the prompt by its words, such as `[sudo] password for pi:`
or `Password>`, so it can miss one, such as `Unlock:` or `API key:`. For such a prompt, turn on
**Hide what's typed** in the **More** menu (**⋯**) first; it lasts for one line. Once hidden, the line stays
hidden until you press **Enter**, or untick **Hide what's typed**, which clears the line. This is
for the command line only, not for keys typed in the terminal, and what the board prints back is
in the log.

<details>
<summary>Which prompts hide what you type</summary>
<p></p>

> - `password`, `passphrase`, `passcode` or `PIN`, where the prompt ends in a colon no more than
>   80 characters after the word, with no other colon between them: `[sudo] password for pi:`
> - one of those, `pass`, `OTP`, `token`, `secret`, `secret key`, `one-time code`,
>   `verification code`, `authentication code`, or one of 32 words for "password" in other
>   languages, just before a `:`, `>` or `?` at the prompt's end (a space may come before the
>   `:`): `Password>`, `Mot de passe :`
>
> **Any other prompt is not recognised, so what you type there shows:** such as `Unlock:`,
> `Passwd:`, `API key:` or `Password >` (with a space before the `>`). For these, turn on **Hide
> what's typed** first. The other way round, the line can also hide at text that only looks like
> such a prompt, such as `Show secret?`.

</details>

---

## Tab completion

<kbd>Tab</kbd> in the command line can ask the board's own shell for the names that fit: a
command, a file or a folder. **It is off by default:** <kbd>Tab</kbd> then sends nothing and
offers your earlier commands. To turn it on, tick **Tab asks the board for names** in the
terminal's **More** menu (**⋯**). Rest the pointer on it to see what it sends.

> [!WARNING]
> **Once it is on, <kbd>Tab</kbd> sends a line to the board before you press Enter,** at a
> prompt that ends in `# `, `$ ` or `% `. A bootloader or a program whose prompt ends the same way
> gets that line too. When a <kbd>Tab</kbd>'s list was cut short, each letter you type after it
> asks the board again.
>
> - Leave it off for a board whose bootloader or programs show such a prompt, or that can restart
>   without printing anything.
> - **It stays on for that port or address, whichever board is there.** Check it before you
>   connect another board there.

- **Each serial port, or console server's address, has its own choice,** kept after the app
  closes. The app remembers 50 ports and addresses; one it drops is off again. A settings file
  you import (**Preferences → Advanced → Move your settings**) cannot turn it on.
- **Turned off while a <kbd>Tab</kbd> is asking,** the <kbd>Tab</kbd> ends: nothing more of it is
  sent, except the rest of a line already going. On or off, <kbd>Ctrl+C</kbd> is sent at once,
  also while a <kbd>Tab</kbd> waits.
- **It is for the command line only.** In the terminal, <kbd>Tab</kbd> goes to the board like any
  other key, and the board's own shell may complete there.

Once it is on:

- One name goes in; several open a list above the line. <kbd>Tab</kbd> and <kbd>↑</kbd> /
  <kbd>↓</kbd> step through it, and <kbd>Enter</kbd> keeps one. <kbd>Esc</kbd> puts back what you
  typed, with any letters all the names share added.
- Where no shell's prompt shows, <kbd>Tab</kbd> sends nothing and offers your earlier commands,
  with a short note why, such as *not at a shell's prompt*. At a prompt that ends in `# `, `$ ` or
  `% `, it first checks that a shell answers.
- If you sent commands before the prompt came back, <kbd>Tab</kbd> says *typed ahead · Enter at
  the prompt starts Tab again*.

<details>
<summary>What the command line's Tab sends to the board, once it is on</summary>
<p></p>

> **Where it asks:** only at a shell's prompt, a line that ends in `# `, `$ ` or `% `. Never at a
> prompt that ends in `> `, such as U-Boot's `=> ` or Python's `>>> `. A percentage or a row of
> `#` does not count as a prompt. It does not ask either while keys you typed in the terminal are
> still unsent.
>
> **What it sends,** in up to three lines:
>
> 1. **A check that a shell is there:** an `echo` line that only a shell answers correctly. The
>    app sends it on a new connection, after a login, when the prompt looks different from the
>    last one a shell answered at, and after anything that may have restarted the board: a kernel
>    starting, **Send break**, or a change of DTR or RTS. If the right answer does not come within
>    2 seconds, <kbd>Tab</kbd> offers your earlier commands instead, until you next press
>    **Enter** or <kbd>Ctrl+C</kbd>. The check line has still gone to whatever showed the prompt.
> 2. **A small function, `_flx`:** sent once to a shell that answered, and again to a new shell,
>    such as after `su`. It uses only the shell's own commands: it starts no program, writes
>    nothing and changes none of the shell's settings.
> 3. **The question:** `_flx` with the word you are completing, in quotes, so the shell never runs
>    the word itself. The list shows up to 100 names; a longer one is cut short.
>
> **Stopping it:** <kbd>Ctrl+C</kbd>, **Send break** or a change of DTR or RTS goes to the board at
> once and ends a waiting <kbd>Tab</kbd>. If part of a <kbd>Tab</kbd>'s line had already gone, one
> <kbd>Ctrl+C</kbd> clears it, so your keys never join it. Every <kbd>Tab</kbd> ends within 10
> seconds.
>
> **What can still go wrong:** a <kbd>Tab</kbd>'s line can reach the wrong program: one whose own
> text stops at `# `, `$ ` or `% `, a board that restarted without printing anything, or another
> program you started that shows the same prompt.
>
> **What you may see:** the questions and answers stay out of the terminal and the log, even a
> late answer. Two things can still show: an echo cut short by <kbd>Ctrl+C</kbd>, ending in `^C`,
> and a late `_flx: not found`. The lines can also end up in the shell's own history.

</details>

**Not covered:** sending files (XMODEM and the like), and a console server port in telnet mode.
