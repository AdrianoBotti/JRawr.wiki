# Files and Import

JRawr reads and writes the original **Rawr character XML** format. Use the **Character** menu in
the top bar for all file actions.

## Character menu

| Action | What it does |
|---|---|
| **New** | Starts a new character |
| **Open…** | Opens a saved character from the server or uploads an XML file |
| **Import…** | Imports Rawr XML by paste or file, with missing-item handling |
| **Save** | Saves the current character to its file |
| **Save As…** | Saves under a new file name |
| **Download XML** | Downloads the current character as an XML file |

The dot next to the character name means there are unsaved changes. JRawr does not autosave.

## New and Open

- **New** starts an empty character. If the current character has unsaved changes, JRawr offers
  **Cancel**, **Discard & New**, **Save As… & New** and **Save & New**.
- **Open…** lists the characters saved in the user data directory. Choose **Open** or **Delete**.
- You can also choose an XML file from your computer. Selecting a file opens it immediately.

## Import

![Import dialog](images/import.png)

Use **Character → Import…** to paste Rawr XML or upload a file. The importer accepts XML up to
**10 MB**.

- **Character XML**: paste the XML text.
- **…or upload a file**: choose an XML file from your computer.
- **Import into editor** loads the character.

After parsing, JRawr may report **Missing items**: the character references items that are not in
the local item cache. You then choose:

- **Fetch and import**: contacts the configured item source once for each missing item, then loads
  the character. This needs network access and can take a few seconds.
- **Import without fetching**: loads the character without the missing items. Some slots may be
  empty and the rating may be incomplete.
- **Cancel**: returns to the import form.

The item source is configured in [[Tools and Data]] (Item editor).

### Import errors

| Message | Meaning |
|---|---|
| **Paste the XML or choose a file** | The form was submitted without character XML |
| **The character file's model is not supported yet** | The XML uses a model JRawr does not know |
| **That XML could not be parsed** | The input is not valid Rawr character XML |
| **The uploaded file is larger than 10 MB** | Reduce the file or paste only the character data |

## In-game exporter addon

[JRawrCharacterExporter](https://github.com/AdrianoBotti/JRawrCharacterExporter) is a WotLK 3.3.5
addon that exports the active character as Rawr XML.

1. Install the addon in the game.
2. Run `/jrawr` in game.
3. Copy the generated XML.
4. In JRawr, open **Character → Import…**, paste the XML and import it.

## Save, Save As and Download XML

- **Save** writes the character to its current file. A new character without a file name opens the
  **Save As** dialog.
- **Save As…** asks for a name and adds `.xml` automatically. If the file exists, JRawr asks before
  overwriting it.
- **Download XML** sends the current character to your browser as a download. Use it for manual
  backups or to move a character to another machine.

Saved characters live in the user data directory:

- Linux: `${XDG_DATA_HOME:-$HOME/.local/share}/jrawr`
- Windows: `%LOCALAPPDATA%\JRawr`

Back up that directory to preserve characters, saved talent specs, item filters, item costs and
fetched or custom items. See [[Getting Started]].
