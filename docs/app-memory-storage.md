# LogAtelier's memory and storage

This page is about LogAtelier itself on your PC: the memory it uses while it runs, and the caches
it keeps on disk so that files open faster the next time. **Preferences → Memory & storage** shows
both. For example, it shows how much disk the unpacked copies of archives you opened take, and you
can clear them there.

| To | See |
|---|---|
| See how much memory and disk the app uses | [Memory & storage](#memory--storage) |
| Clear the caches, or change their limits | [Caches on disk](#caches-on-disk) |
| Know why a tab you have not used for a while sleeps | [Many tabs](#many-tabs) |

---

## Memory & storage

**Preferences → Memory & storage**, or a click on the memory figure in the window's corner (shown
while **Show RAM in the window's corner** is on, as it is by default), shows what the app uses:

- the memory the app has in use, and this PC's installed and free memory;
- each log or console tab, and whether it is **Live** (capturing), **Awake** or **Asleep**. An
  awake or live tab shows its lines, and a file's size if it has one;
- the caches on disk, below;
- your own files kept on disk (dropped lines), with **Open folder**;
- the logs whose notes and observations are kept on this PC, each with **Show list…**.

A log file's text stays on disk and is read as needed, so its size is shown apart from memory.
What the app keeps about each line, such as where it starts, its time and its tag, is in memory.

---

## Caches on disk

The app keeps three caches, so that a file opens faster the next time:

| Cache | Holds | Limit&nbsp;by&nbsp;default |
|---|---|---|
| **Index&nbsp;cache** | What was learned from files you opened, such as where their lines start, their times and their tags. Up to 2,000 entries | 2 GB |
| **Converted&nbsp;copies** | Android Studio exports you opened, whole, as their lines | 4 GB |
| **Unpacked&nbsp;bundles** | The logs of the `.zip`, `.7z` and `.gz` files you opened, whole | 4 GB |

Each row shows:

- its size against its limit, such as *1.3 GB of 2 GB · 41 files*, or *Empty*;
- its limit, which you can set from 1 GB to 16 GB. If you set it below the cache's size, the
  files used longest ago are removed right away, until the cache fits;
- **Clear**, which empties that cache.

**Show in folder** opens the folder the caches are kept in, with a folder for each, named as its
row. **Clear all caches** empties all three.

**Clearing leaves alone what an open tab uses,** asleep or not. A file whose cache you cleared
opens from the original file the next time, as it did the first time, so the original must still
be there.

The working copies of bug reports you opened are not in these caches. The app deletes them by
itself at a later start, once no tab uses them.

**When a tab's logs are bigger than the Unpacked bundles limit,** such as a large archive or a
set of `.dlt.gz` files opened as one log, they are not unpacked. The tab says how much they need
(or that they need more than the limit), with **Change the limit…** and **Open again**.

---

## Many tabs

**When more than 20 file tabs are awake,** the ones you looked at longest ago go to sleep: they
let go of most of their memory.

- **These stay awake:** the tab in front, tabs in windows of their own, and tabs still at work,
  such as exporting.
- **A sleeping tab wakes** when you go to it. If its file is gone by then, its lines are gone too.
- **[A search of every tab](find-search-spans.md#search-several-tabs)** searches sleeping tabs
  without waking them.
- **A Live tab never sleeps;** it has a limit on its lines instead. See
  [How many lines a tab keeps](live-capture.md#how-many-lines-a-tab-keeps).
- **A file's tab holds the whole file,** unless that needs more memory than is free: then it
  shows the newest lines, and says so.
