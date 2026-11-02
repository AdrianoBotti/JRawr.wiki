# Troubleshooting

## The application will not start

| Symptom | Check |
|---|---|
| **jrawr.jar was not found** | Extract the full archive and run the launcher from the folder that contains `jrawr.jar` |
| **Game data was not found** | Keep the `data/` directory next to `jrawr.jar`; re-extract the release if it is missing |
| **Java 25 or newer is required** | Install Java 25, use a platform archive with the bundled runtime, or set `JRAWR_JAVA` |
| **Permission denied** on Linux | Run `chmod +x jrawr.sh` and try again |
| The browser cannot connect | Keep the launcher terminal open and check that it reached the startup message |
| **Port 8080 is already in use** | Run with another port, for example `JRAWR_PORT=9090 ./jrawr.sh` |

The launcher prints startup information and errors to the terminal. Read the last lines before the
window closes or the process exits.

## The interface does not respond

JRawr loads htmx from unpkg. If the browser cannot reach the CDN, buttons and panels will not
update. Check internet access and any firewall or proxy, then reload the page. Icons are hotlinked
from the configured icon site and need network access as well.

If only icons are missing, open [[Settings and Appearance]] and try another icon source or a
custom icon URL template.

## A character has no rating or says "Incomplete character"

Common causes:

- A required slot is empty.
- The character references items that are missing from the local cache.
- A model-specific option is missing or invalid.
- The selected class/model does not match the character's gear or talents.

Open [[Build Editor]] and inspect the Gear tab and the reason shown in the rating strip. For missing
items, use **Character → Import…** and choose **Fetch and import**, or add the items in the item
editor. See [[Tools and Data]].

## Item fetching fails

- Check network access to the selected item source in [[Tools and Data]].
- Try another preset: Wowhead (WotLK), wotlkdb (AoWoW) or EvoWow.
- A custom source must be an absolute `http(s)` URL containing `{id}`.
- Fetching processes up to 50 IDs per batch; split larger lists.
- Failed fetches leave the local cache unchanged. Retry from the result row.

## Import fails

| Message | Fix |
|---|---|
| **Paste the XML or choose a file** | Provide character XML or choose an XML file |
| **That XML could not be parsed** | Use valid original Rawr character XML |
| **The character file's model is not supported yet** | Check the `<CurrentModel>` value; JRawr supports the 20 WotLK models listed in the repository README |
| **The uploaded file is larger than 10 MB** | Reduce the file or paste only the character XML |

If the import reports missing items, choose **Fetch and import** or **Import without fetching**.
See [[Files and Import]].

## The optimizer is slow

- Limit **Slots to optimize**.
- Use a **Pool cap per slot** instead of **All items**.
- Lower **Thoroughness** or use the **Minimal (greedy)** gear-only upgrade list for a first pass.
- Use the **Custom item pool** when you only want to consider available items.
- Check the performance settings in **Optimize → Advanced**.

A run can be cancelled at any time; cancelling leaves the character unchanged.

## The optimizer found no improvement

The current setup may already be best for the selected target, slots, pool and constraints. Check
that the relevant slots are selected, that the item pool contains the items you expect, and that
constraints are not excluding better setups. Constraints are saved with the character.

## Where are my characters and settings?

Characters, saved talent specs, item filters, item costs and fetched or custom items are in the
user data directory:

- Linux: `${XDG_DATA_HOME:-$HOME/.local/share}/jrawr`
- Windows: `%LOCALAPPDATA%\JRawr`

Copy that directory to back up your data. Browser preferences such as the icon source, calculation
settings and appearance theme are stored in the browser. Clearing site data resets them.

## How do I reset the interface?

- Open **Appearance → Reset palette** to restore the default theme.
- To reset all browser settings, clear site data for `127.0.0.1:8080`.
- To reset item data, use the item editor to remove fetched or custom items; base items cannot be
  changed.
- Deleting the user data directory removes saved characters and user item data. Back it up first.

## Security and known limitations

- JRawr has no authentication, TLS or database. Do not expose it to untrusted networks.
- The game data is fixed at WotLK 3.3.5a. JRawr does not add new game-data updates or model
  features.
- The original Armory and Wowhead character importers are not ported.
- htmx is loaded from unpkg; the interface needs internet access.
- Item icons are hotlinked and not redistributed.
- Adding items by ID and fetching missing items need network access to the item source.
- The bundled JRE is pinned; Java security updates require a new JRawr release. Set `JRAWR_JAVA` if
  you manage your own Java runtime.
- Bundled archives are provided for x64 Linux and Windows. Other platforms can use the universal
  archive with Java 25.

## Getting help

Open an issue at <https://github.com/AdrianoBotti/JRawr/issues>. Include:

- The JRawr version.
- The Java version and operating system.
- The model or character involved, with personal data removed.
- The expected result and what happened.
- The character XML when the problem is engine-related, plus the relevant golden fixture name if
  you have one.
