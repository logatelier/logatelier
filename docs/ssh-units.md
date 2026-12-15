# SSH units

A Linux or QNX unit you reach over SSH, such as an ECU on a bench, can be added as a device.
Its tab shows what is on your bench at a glance: which unit it is, the system and kernel build
it runs, how long it has been up, and whether it is connected. Reading the unit's log, files and
shell over SSH is not in this version.

| To | See |
|---|---|
| Add a unit and see its details | [Add a unit](#add-a-unit) |
| Use your ssh config, a port or a jump host | [How the app connects](#how-the-app-connects) |
| Log in with a key, a password or a code, or handle a changed key | [Logging in](#logging-in) |
| Rename, reopen or remove a unit | [The unit's tab](#the-units-tab) |
| Know why it does not connect | [When the connection fails](#when-the-connection-fails) |

---

## Add a unit

Say a Linux ECU on your bench answers at `192.168.1.20`, and you log in as `root`.

1. Choose **Device → Add device → Over SSH…**. The **Add a device over SSH** card opens.
2. In **Address**, type `root@192.168.1.20`. In **Name**, you can type a name of your own, such
   as *Linux ECU bench*, or leave it empty.
3. Select **Add and open**. The app saves the unit, opens its tab and connects.
4. The first time, a card shows the unit's key type and fingerprint. Select **Connect** to trust
   it. <kbd>Enter</kbd> cancels, so a key is only trusted on purpose.
5. If the unit asks for a password, a card asks for it: see [Logging in](#logging-in).

The tab's **Overview** then shows the unit's details:

| Card | Shows |
|---|---|
| **Unit** | Its name, address, host name, model, machine (such as `aarch64`) and user |
| **System** | Its operating system, kernel and kernel build |
| **This&nbsp;boot** | How long it has been up, its clock, and when this was read |

They are read from the unit each time it connects. A value the unit does not give is left out,
such as the up time where there is no `/proc/uptime`.

The list of units stays on this PC. A settings file you export (**Preferences → Advanced → Move
your settings**) does not hold it, so on another PC you add your units again.

---

## How the app connects

The app uses Windows' own OpenSSH client, in `C:\Windows\System32\OpenSSH` on most PCs, never
another `ssh` found on the PATH. It is a Windows feature that can be missing: the **Add a device
over SSH** card then says OpenSSH is not installed and where it looked. You can add it from
Windows' optional features (**OpenSSH Client**).

The app hands the **Address** to `ssh` as you typed it. So it also takes a `Host` from your ssh
config (usually `.ssh\config` in your user folder), with the port, key and jump host
(`ProxyJump`) the config gives it: that is the way to reach a unit on another port or through
another computer. Where your config does not set them, the app adds a 10-second limit to connect,
and a check every 5 seconds that the unit is still there.

---

## Logging in

| The unit asks for | What happens |
|---|---|
| Nothing (a key login) | It connects |
| You to accept its key, the first time | A card shows the key's type and fingerprint. **Connect** accepts it; <kbd>Enter</kbd> cancels |
| A password, or a key's passphrase | A card asks for it. It is kept in memory, so the unit does not ask again while the app runs, and never saved to disk |
| A one-time code | A card asks for it, and it is not kept |
| You to choose, as its key has changed | A card shows the new key and the known one: see below |

**A kept password or passphrase is forgotten:**

- when the app closes;
- when it stops working, such as when the unit refuses it;
- once you remove the unit and its tab is closed.

**What counts as a password:** any prompt that ends in `password:`, whatever words come before,
even `One-time password:`. What you type there is kept, and sent again to that same prompt.
Answers to other prompts, such as a one-time code, are not kept; only a key's passphrase is.

**When the unit's key has changed,** as after you swap the ECU at that address or reflash it, a
card shows the new key and the one this PC knows, and nothing connects until you choose. **Use
the new key** has OpenSSH take the old key out of your known hosts and connects; the file from
before is kept beside it as `.old`. **Keep the old key** (also <kbd>Enter</kbd>) connects nothing.

**These cards need OpenSSH 8.5 or later.** To see yours, run
`C:\Windows\System32\OpenSSH\ssh.exe -V` in a terminal. An older one cannot ask you anything, so a
connection works only with both of these:

- a unit whose key this PC already knows, or an ssh config that accepts new keys
  (`StrictHostKeyChecking accept-new`);
- a key login that needs no passphrase, or whose key an ssh agent holds.

With an older OpenSSH, a unit that refuses the login makes the tab say that this PC's OpenSSH
cannot ask for a password. A unit whose key is not known makes it say only that its key was not
accepted: accept the key once by connecting with `ssh` in a terminal, or update OpenSSH.

---

## The unit's tab

The tab has one page, the unit's **Overview** (see [Add a unit](#add-a-unit)).

- **Rename…** gives the unit a name of your own.
- **Device → Open device tab** and **Device → Name this device…** work with SSH units too. When
  any SSH unit is listed, or more than one device is, they first ask which on the **Which
  device?** card. If a device's or unit's tab is already the one showing, they take that one
  without asking.
- **The tab is not reopened when the app starts again;** the unit stays in the list. To open it,
  choose **Device → Open device tab** and pick the unit.

**To remove a unit:**

1. Choose **Device → Open device tab**. The **Which device?** card opens, listing your devices and
   units. If no card opens, a device's or unit's tab was in front, and the menu just showed it:
   click a log's tab, then choose the menu item again.
2. Point at the unit's row: a trash icon shows at its right end. Select it, or select the row and
   press <kbd>Del</kbd>.

The row stays on the card, dimmed and marked *removed*, until the card closes, and a curved back
arrow takes the trash icon's place. To keep the unit after all, select that arrow, or press
<kbd>Del</kbd> on the row again, or <kbd>Ctrl+Z</kbd> for the last one removed.

---

## When the connection fails

If the first connection fails, the tab says why in a few words, and waits for **Try again**. For
example:

- *No unit answers at 192.168.1.20 – check the address and the network*
- *Linux ECU bench refused the login – check the user name, the key or the password*
- *192.168.1.20 answers, but no SSH server does – check that sshd runs on the unit*

For a failure it does not recognise, it says only that it could not connect. **Copy details**
copies ssh's own message for a bug report. It can name the unit's address and your user name, so
read it before you share it.

**If a connected unit goes away,** the tab says since when and keeps trying, 3 seconds apart. A
unit that just disappears can take about 15 seconds to notice, and a try with no answer can take
10 seconds. The app stops trying when waiting cannot help, such as when the unit comes back with a
changed key or refuses the login.
