# Decoded values

Many log lines write a value as a number or a code, and only make sense if you know what it stands
for. LogAtelier can show that meaning right after the value, as a label:

| The line | With a label |
|---|---|
| `Unknown stream type: 9 for client 3412` | `Unknown stream type: 9 ‹TTS› for client 3412` |
| `type = OPEN` | `type = OPEN ‹Window opening›` |

The line itself does not change: the label is only shown beside the value.

<p align="center">
<img src="../images/decoded.png" alt="Labels after the values in a car's log, and a frame of raw bytes decoded, its fields listed in the Selected line panel" width="100%">
</p>

Three words come up on this page:

- **Label**: the name shown after a value, such as *‹TTS›*.
- **Decoder**: the rule that adds labels. It says which lines to look at, where the value is in
  them, and the label for each code.
- **Fieldbook**: a file of decoders. LogAtelier keeps the decoders you make in a fieldbook of your
  own. Others can give you theirs, as `.toml` files (plain text).

| To | See |
|---|---|
| Label a value | [Make a decoder](#make-a-decoder) |
| Find or copy lines by their labels | [Find lines by their labels](#find-lines-by-their-labels) |
| Use decoders someone else made, or give yours | [Share decoders](#share-decoders) |
| See what a value means | [Descriptions](#descriptions) |
| Label the hex data in a line, or write decoders by hand | [Write a fieldbook](#write-a-fieldbook) |

---

## Make a decoder

As an example, take this line from the audio service:

`Unknown stream type: 9 for client 3412`

The 9 is a stream type, and 9 means TTS (text to speech). The client number is different on every
line. To have LogAtelier label the stream type on every line like this one:

1. Right-click the line and choose **Decode a value…**. A card opens over the log, with the line's
   message in its **Message** box.
2. In the **Message** box, drag over the `9`, then select **Labeled**. This marks where the value
   is.
3. Drag over `3412`, then select **Varies**: any text can stand there. Other lines get the label
   only when the rest of their message reads the same, here `Unknown stream type:` and `for
   client`.
4. Under the message, type a **Name** for the value, such as `Stream type`. The name shows with the
   value in the [Selected line panel](reading-the-log.md#the-selected-line-panel).
5. The table lists the codes this log has in that place, and how many lines have each. Type a
   label beside each code you know: `TTS` beside 9, `MUSIC` beside 3. To add a code the log does
   not have, type it in the empty last row.
   **To fill many at once,** copy a list with one code a line, such as `9 TTS`, `9=TTS`, or
   Android's own source lines like `public static final int STREAM_TTS = 9;`. Then right-click
   the table → **Paste a list**, or click it and press <kbd>Ctrl+V</kbd>.
6. Select **Save**, or press <kbd>Enter</kbd>. **Save** stays greyed until each part marked
   **Labeled** has at least one label.

Every line like this one now shows its label, `Unknown stream type: 9 ‹TTS› for client 3412`, in
every tab, those already open too. A code with no label is left as it is.

More you can do in the card:

- **Several values in one line:** mark each one **Labeled**. Each gets its own name and labels.
- **Which lines it is for:** the box under the message, such as **Only lines tagged
  AudioService**, keeps the decoder to lines with the same tag. It is ticked by default. Untick it to
  label the same message under any tag. In a DLT log it reads like **Only lines from APID CANM ·
  CTID RCV**.
- **Codes written in hex, or as words:** choose how in **Codes written as**: **Decimal**, **Hex
  with 0x**, **Hex without 0x**, or **Text** for words such as `OPEN`.
- **Several flags in one number:** choose **Flags** in place of **One label**, and give each bit a
  label. A code then shows the labels of all the bits it holds.

To change a decoder later, choose **Decode a value…** on a line it labels. To delete it, select
**Delete decoder** at the card's bottom left. The message that says it was deleted has an **Undo**
button, while it shows.

To hide all labels, or show them again, choose **View → Labels on values**.

---

## Find lines by their labels

The query bar above the log, and Search, look at each line as it was written, so they do not see
labels. To find lines by a label there, type `label:` and the label, such as `label:TTS`. This
works also while labels are hidden. As you type, LogAtelier lists the labels your decoders give.
Put quotes around a label with a space in it: `label:"Window opening"`.

Find (<kbd>Ctrl+F</kbd>) looks at what the log shows, so it finds labels too, while they show.
[Find, Search and Spans](find-search-spans.md) says how the three differ.

**Copy** copies lines as the log shows them, with their labels. **Copy as → Line as written**
(<kbd>Ctrl+Shift+C</kbd>) copies them without.

---

## Share decoders

**File → Manage decoders…** lists the decoders you made, under **Yours**, and every fieldbook you
added.

| To | In File → Manage decoders…, select |
|---|---|
| Give your decoders to someone | **Export yours…**, then send the `.toml` file it saves |
| Use a fieldbook | **Add fieldbook file…** |
| Use every fieldbook in a folder | **Add fieldbooks folder…**. A fieldbook put in the folder later is used too |

LogAtelier does not copy an added fieldbook: it reads it where it is, so leave it there. Whenever
the file is saved again, the labels follow by themselves. To take a new version someone sends you,
save it over the old file.

Each added fieldbook has a row, with a switch to turn its labels on or off. The row also says what
state the file is in:

| The row says | What it means |
|---|---|
| *4 decoders* | The file is read, with 4 decoders in it |
| *· earlier text used* | The file's last save has a mistake. LogAtelier keeps the labels it read before that save |
| *1 problem* | The file has a mistake, and is not used until it is fixed. Select the row and press <kbd>Enter</kbd> to see where |
| *file not found* / *not read* | The file is gone, or cannot be read. It is used again as soon as it is back |

**To change a decoder from a fieldbook you added,** choose **Decode a value…** on a line it labels.
The card opens only decoders it could have made itself. For others, such as those that label hex
data, **Decode a value…** is greyed and says to change them in their file. When the card opens,
change the decoder and save: your version is used from then on. To go back to the fieldbook's own,
select **Use the file's version** at the card's bottom left.

**To stop using one decoder from a fieldbook you added,** open the fieldbook's row and select
**Remove this decoder** (the trash-can icon) beside the decoder. The fieldbook itself does not
change. If you had changed that decoder, your version goes too. **Bring back this decoder**, in the
same place, uses it again.

When two decoders label the same value, only the first one's label shows: yours first, then the
files you added, then the folders, each in the order you added them.

---

## Descriptions

A fieldbook can also say what its values mean, in the words of whoever wrote it. For example,
where a door's value is *Not available*, it can add: *The door's sensor sent no reading. Check its
plug in the door.*

- **To read it,** rest the pointer on the label in the log, such as *‹Passenger door: Not
  available›*.
- **To read more,** select the line. In the **Selected line** panel's **Fieldbook** section,
  select the **Show descriptions** button (**ⓘ**) at the right end of its heading, then the
  value's row. A box under the rows says what the value is and what its code means. If the
  fieldbook explains only the whole line, the box shows that, under **This line**.
- **To copy it,** select the **Copy description** button at the box's top right.
- **To make the box taller or shorter,** drag the divider above it.

Descriptions are hidden by default, so the rows keep their room. The button shows only on lines
that have descriptions, and your choice holds for every tab. Select it again to hide them.

A log exported as a web page (`.html`) shows descriptions too, when you select a field there.

---

## Write a fieldbook

A fieldbook is a plain text file that you can write by hand. It can do what the card does, and
more:

- **Label the fields of hex data** in a line (a payload), such as `data=2A 01 FF`. Each field gets
  a label: `01 ‹Driver door: Open›`.
- **Show a field's value in place of its bytes,** so a long payload reads as words. Pointing at the
  value shows its bytes.
- **Read a message logged over several lines as one.**
- **Say what lines, fields and values mean,** as [descriptions](#descriptions).

The quickest start: make a decoder in the card, select **Export yours…**, and open the file it
saves in a text editor. The stream-type decoder above reads much like this:

```toml
[[lines]]
tag  = "AudioService"
line = "Unknown stream type: {stream_type} for client {*}"

[types.stream_type]
names = { 3 = "MUSIC", 9 = "TTS" }
```

[fieldbook_example.toml](fieldbook_example.toml) shows everything a fieldbook can have, each part
with a line from a log and what LogAtelier shows for it. Its lines and codes are invented, and
describe no real device.

To use your file, select **Add fieldbook file…** in **File → Manage decoders…**. If it has a
mistake, its row says *1 problem*: select the row and press <kbd>Enter</kbd> to see where.

Select a line with a payload, and the **Selected line** panel's **Fieldbook** section lists every
field. Click a field to underline its bytes in the line.

<details>
<summary>Details for fieldbook writers</summary>

- **Payload bytes:** hex pairs with one space between them (`01 02 0A`), or one run (`01020A`).
  Bytes written with `0x` or colons, such as `0x01 0x02` or `01:02:0A`, are not read.
- **A payload too short:** in the **Selected line** panel, a field past its end says so, such as
  *Temperature: missing – payload ends*.
- **Values in place of bytes:** `row_value = "replace"`, for the whole file or for one field.
- **`label:` and payloads:** it finds the names a fieldbook gives: a value's, such as `label:Open`,
  a single bit's, and a message's, such as `label:Status`. A field's own name, or a number or text
  in a payload, is not a label.
- **Descriptions:** plain text, up to 500 characters each. A longer one keeps the whole file out,
  as *1 problem*.
- **Folders:** LogAtelier reads the `.toml` files straight inside a folder, the first 200 by name,
  and none in its subfolders. Keep other `.toml` files out of it: each would be read as a
  fieldbook. Within one folder, files that give the same `name` are read as one fieldbook.
- **Limits:**
  - Up to 20 fieldbook files and 20 folders can be added, switched on or off. Past that, adding
    one more asks you to remove one first.
  - A file can be up to 4 MB. A bigger one shows *1 problem* and is used once it is smaller.
  - At most 500 decoders, with 100,000 codes in all, label at the same time. A fieldbook that does
    not fit is left out, and its row says how many more would fit. It joins by itself once there
    is room.

</details>
