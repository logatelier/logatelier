# LogAtelier user guide

LogAtelier is a debugging workbench for Android, automotive and embedded devices. It connects to a
device, captures its logs, and helps you find what went wrong. It also opens the logs you already
have: Android logs and bug reports, DLT logs, kernel and QNX logs, and plain text.

New to LogAtelier? Start with [Getting started](docs/getting-started.md): open your first log,
capture from a device, and find your way around the window. Installing and removing the app are in
the [README](README.md). In the app, **Help → User guide** opens this guide as it is for your
version of the app.

| To | See |
|---|---|
| Open a log file, an archive or a bug report | [Opening logs: Open a file](docs/opening-logs.md#open-a-file) |
| Open a DLT log | [DLT logs: Read a DLT log](docs/dlt-logs.md#read-a-dlt-log) |
| Capture a device's log over USB or Wi-Fi | [Live capture: Connect a device](docs/live-capture.md#connect-a-device) |
| Connect to a board's serial console | [Serial consoles: Connect to a board](docs/serial-consoles.md#connect-to-a-board) |
| Reach a Linux or QNX unit over SSH | [SSH units: Add a unit](docs/ssh-units.md#add-a-unit) |
| Filter the log by tag, level or words | [The query language: Your first query](docs/query-language.md#your-first-query) |
| Jump from one place a word appears to the next | [Find, Search and Spans: Find in the log](docs/find-search-spans.md#find-in-the-log) |
| List every line a query finds, in one tab or several | [Find, Search and Spans: Search](docs/find-search-spans.md#search) |
| Find crashes | [Reading the log: Crashes](docs/reading-the-log.md#crashes) |
| Color and count the lines you care about, in every log you open | [Patterns, Analyze and the Library: Your first pattern](docs/patterns-analyze-library.md#your-first-pattern) |
| See how long each test, app start or map update took, from its start and end lines in the log | [Find, Search and Spans: Time something with a span](docs/find-search-spans.md#time-something-with-a-span) |
| Bookmark lines and write down what you found | [Bookmarks, notes and sharing: Add your findings to a log](docs/bookmarks-notes-sharing.md#add-your-findings-to-a-log) |
| Copy lines, as text or as a table | [Bookmarks, notes and sharing: Copying lines](docs/bookmarks-notes-sharing.md#copying-lines) |
| Capture an issue on a device: the log, the moment it happened and a bug report | [Capturing an issue on a device](docs/capturing-an-issue.md) |
| Mask private values in lines you share | [Your data: Share lines](docs/your-data.md#share-lines) |
| Turn on verbose logging for a tag | [The device tab: Turn on verbose logging for a tag](docs/device-tab.md#turn-on-verbose-logging-for-a-tag) |
| Watch an app's memory | [Memory and performance: Watch an app's memory](docs/memory-performance.md#watch-an-apps-memory) |
| Keep tabs that belong together in a group | [Tabs, groups and windows: Keep tabs that belong together](docs/tabs-windows.md#keep-tabs-that-belong-together) |
| Look up a key | [Keyboard shortcuts](docs/keyboard-shortcuts.md) |
| Find out why LogAtelier does not work as you expect, such as no log from a device | [Questions and fixes](docs/questions-and-fixes.md) |

---

## All pages

**Start here**

- [Getting started](docs/getting-started.md): open your first log, capture from a device or
  connect to a board, and find your way around the window.

**Opening and capturing logs**

- [Opening logs](docs/opening-logs.md): files, archives, bug reports, and which formats open.
- [DLT logs](docs/dlt-logs.md): DLT files and their text exports.
- [Live capture](docs/live-capture.md): an Android device's log as it writes it, over USB or
  Wi-Fi.
- [Serial consoles](docs/serial-consoles.md): a board's console from a COM port or a console
  server.
- [SSH units](docs/ssh-units.md): a Linux or QNX unit reached over SSH.

**Reading and analyzing logs**

- [Reading the log](docs/reading-the-log.md): columns, the Selected line panel, repeated lines,
  crashes, package names, SELinux denials, themes.
- [Decoded values](docs/decoded-values.md): names beside the codes and values in a line, and the
  fields of a payload, from decoders you make or others share.
- [The query language](docs/query-language.md): every word a query can use, to show only the lines
  you want.
- [Find, Search and Spans](docs/find-search-spans.md): jump to words, list every line a query
  finds, and time what happens between a start line and an end line.
- [Patterns, Analyze and the Library](docs/patterns-analyze-library.md): saved queries that color,
  count and chart their lines.

**Keeping and sharing what you found**

- [Bookmarks, notes and sharing](docs/bookmarks-notes-sharing.md): bookmarks, pins, notes,
  observations, copying and saving.
- [Capturing an issue on a device](docs/capturing-an-issue.md): what to set up before an issue, and
  what to collect and send after it.
- [Your data](docs/your-data.md): what leaves your PC, what Redacted masks and misses, and what the
  app keeps.

**Devices**

- [The device tab](docs/device-tab.md): an Android device's properties, files, history, shell and
  engineering settings.
- [Memory and performance](docs/memory-performance.md): a device's memory and CPU, and up to five
  of its apps or processes, beside its log.

**The app**

- [Tabs, groups and windows](docs/tabs-windows.md): tab groups, windows of their own, focus mode,
  Back and Forward.
- [LogAtelier's memory and storage](docs/app-memory-storage.md): the memory and disk the app uses
  on your PC, its caches, and tabs that sleep.
- [Keyboard shortcuts](docs/keyboard-shortcuts.md): the keys, by what they do.
- [Questions and fixes](docs/questions-and-fixes.md): when LogAtelier does not work as you expect.
