# Capturing an issue on a device

An issue you can reproduce on an Android device, a car head unit or a board is easiest to look
into when three things are there: the whole log from before it, the moment it happened marked in
that log, and a bug report taken right after, with the device's own state. This page is the
checklist for that: what to set up before you reproduce the issue, what to do when it happens,
and what to collect and send after.

| To | See |
|---|---|
| Set things up before you reproduce the issue | [Before it happens](#before-it-happens) |
| Mark the moment it happens | [When it happens](#when-it-happens) |
| Take a bug report, end the recordings and save the log | [Right after](#right-after) |
| Send it to someone | [What to send](#what-to-send) |
| Look into an issue from before you connected | [It happened before you connected](#it-happened-before-you-connected) |

---

## Before it happens

1. **Raise the device's log buffer.** The device writes over its oldest lines, so a small buffer
   loses the lines from before the issue. Switch on **Preferences → General → Set the device's
   log buffer size** and pick a size, such as 16M. The app sets it on the device each time a
   capture starts, so switch it on before the next step. See
   [The device's log buffer size](device-tab.md#the-devices-log-buffer-size).
2. **Connect the device and start capturing.** With the device on USB, or paired over Wi-Fi (see
   [Connect a device](live-capture.md#connect-a-device)), choose **File → New live session**
   (<kbd>Ctrl+T</kbd>). If the new tab is not capturing yet, press **Start** (<kbd>F5</kbd>).
3. **Capture every buffer.** Select the **More actions** button (**⋯**, at the right end of the
   row above the log) → **Buffer** → `all`. Pick it now, before you record: picking a buffer
   later ends the recording. It also clears the tab, unless you switched off **Clear the view when
   capture starts**. See [Choose which log](live-capture.md#choose-which-log).
4. **On a car head unit or a board, connect its console too.** Choose **File → New serial
   session…**. It shows what the board prints on its console, such as the bootloader's and the
   kernel's lines. Opening the port can restart some boards, so do this before you record. See
   [Connect to a board](serial-consoles.md#connect-to-a-board).
5. **Check the device's clock.** Choose **Device → Open device tab**. On its **Overview**, under
   **This boot**, the **Device clock** row says how far the device's clock is off this PC's, from
   2 seconds up; a different time zone shows as hours off. The log's times are the device's, so
   note the difference for the people who read them. See [Overview](device-tab.md#overview).
6. **Record.** In the Live tab, choose **Session → Record…** (<kbd>F9</kbd>), and in the
   console's tab too. Every line from then on goes to a file, even after the tab starts dropping
   its oldest lines at its limit. If the app closes or crashes in the middle, it offers to finish
   the file the next time it starts. See [Record to a file](live-capture.md#record-to-a-file).

If the issue prints a line you know, such as a crash or an error, a pattern can watch for it: in
the pattern's card, **When it matches in Live** can notify you, play a sound, or pause the capture
at that line. See [Alerts](patterns-analyze-library.md#alerts). For a long run, see
[Unattended runs](live-capture.md#unattended-runs), so the PC does not sleep and stop the capture.

---

## When it happens

- **Mark the moment with an observation.** If the log is moving, press **Pause**
  (<kbd>Ctrl+Shift+Space</kbd>) first: the view holds still while the capture and the recording
  go on. Click a line from about that moment; it need not be the exact one. Press <kbd>Ctrl+M</kbd>
  (**Edit → Observation → Add observation…**) and give the moment a short title, such as *Screen
  froze after the second tap*. It goes in as a row of its own after that line, with the log's
  time there, and the **Timeline** page lists it with the run's other moments. Then press
  **Resume**. See
  [Observations and the Timeline](bookmarks-notes-sharing.md#observations-and-the-timeline).
- **Busy with the device? Mark now, write later.** Press <kbd>Ctrl+M</kbd> and then **Add**
  without words: the row shows as *Observation 1*. When you have a moment, right-click it →
  **Observation → Edit observation…** and give it its title.
- **Write the details in the Summary.** An observation is one line. For the rest, such as the
  steps that led to it and what the device did, open the **Notes** page (<kbd>Ctrl+Shift+O</kbd>)
  and write in its **Summary**, under the observation's title, so the reader can match the two.
  See [The Notes page and its Summary](bookmarks-notes-sharing.md#the-notes-page-and-its-summary).
- **Keep the capture running.** **Stop** (<kbd>F5</kbd>), picking another buffer and closing the
  tab all end the recording.

Your observations and the Summary go into the recording and the `.zip` you save, so the person
you send them to sees them.

A bookmark (<kbd>Ctrl+F2</kbd>) marks a line for you alone: it stays on this PC and is not in a
file you send. See [Bookmarks](bookmarks-notes-sharing.md#bookmarks).

---

## Right after

1. **Take a bug report.** Select **Take bug report** at the top of the device tab. Besides the
   log, it holds the state of Android's system services and its error logs. Take it soon, while
   the device still holds the issue's lines. A message says where it was saved and how large it
   is, with **Show in folder**. It needs Android 7 or newer; an older device says it is not
   supported. See [Take a bug report](device-tab.md#take-a-bug-report).
2. **End each recording.** Press **Record** again (<kbd>F9</kbd>) in each tab. A message says how
   many lines the recording holds and where, with **Show in folder**. The recording is a `.zip`
   with the whole run from when you started it, and your observations and Summary.
3. **Save the Live tab too.** Choose **File → Save…** (<kbd>Ctrl+S</kbd>) and save it as a
   `.zip`. It also holds the lines the tab had before you started recording, such as the ones
   the device sent when the capture started. See
   [Save, Save as and Export](bookmarks-notes-sharing.md#save-save-as-and-export).

---

## What to send

- **The files,** each with a part of the story: the recordings (the whole run with your
  observations and Summary, the console's too), the bug report (the device's state right after),
  and the saved `.zip` (the lines from before the recording).
- **The moments:** on the **Timeline** page (**View → Dock pages → Timeline**,
  <kbd>Ctrl+Shift+M</kbd>), select your observations and press <kbd>Ctrl+C</kbd>: each is copied
  as a line with the log's time, ready to paste, and your Summary gives the details under each
  title. These copies mask nothing.
- **The device's details:** **Copy build summary**, at the top of the device tab, copies the
  name you gave it, its maker, model, Android build and security patch, fingerprint, CPU, kernel,
  boot reason, root and SELinux. It includes the serial number, unmasked. See
  [Overview](device-tab.md#overview).
- **What they hold:** the recordings and the bug report hold the device's whole log and state,
  unmasked.
- **To mask private values in lines you copy,** use **Copy as → Redacted**. It does not find every
  one, so read the copy. See [Your data](your-data.md).

---

## It happened before you connected

The device tab's **History** page shows the last reboot and its reason, opens the log the device
kept from before it (on a user build, only security events), and lists the crashes Android kept.
Look before the device is switched off: switching it off usually loses that log. See
[History](device-tab.md#history).
