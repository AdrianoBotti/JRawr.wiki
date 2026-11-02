# Settings and Appearance

The **Settings** and **Appearance** dialogs are global to the browser. They are not stored inside a
character file.

## Settings

![Settings dialog](images/settings.png)

### Calculation

| Setting | Options | Effect |
|---|---|---|
| **Profession-gated enchants** | Hide when the profession is missing / Show all enchants | The Rawr default hides enchanter, engineer, inscription, leatherworking and tailoring enchants unless the character has that profession |
| **Proc effect calculation** | Simple / Advanced / Interpolated | Simple uses the closed-form uptime, Advanced integrates the proc model, and Interpolated balances accuracy with speed (the original default) |
| **Combined effect calculation** | Linear interpolation / Interpolated (original default) / Exact | Chooses how the incomplete beta function is evaluated when several proc effects are combined; Exact is the slowest |

These settings are saved in browser cookies and apply to subsequent calculations in that browser.

### Icons

- **Icon source** selects the site icons are hotlinked from. `zamimg` is the default.
- **Advanced → Icon URL template** overrides the selected source. It must be an absolute `http(s)`
  URL containing the literal `{icon}` placeholder.
- JRawr never downloads or stores icon images; the browser loads them from the icon site. If icons
  are missing, check network access or choose another source.

### Optimizer performance

The optimizer's **Advanced** tab contains the performance settings:

- **Use multithreading**: enable or disable parallel candidate evaluation.
- **Optimizer threads**: the thread count used when multithreading is enabled.

Parallel evaluation is only used for models whose results are verified identical to a sequential
run. Other models stay single-threaded, even when multithreading is enabled.

## Appearance

![Appearance drawer](images/appearance.png)

The Appearance drawer edits the interface palette and typography and applies changes immediately to
the app behind it.

- **Presets**: Umber (default), Midnight, Parchment and High contrast.
- **My themes**: save the current palette under a name, then apply it later. Saving with an existing
  name overwrites that theme.
- **Surfaces and controls**: edit the individual color tokens for backgrounds, panels, cards,
  inputs, text, accents, quality colors and states.
- **Reset palette** restores the default palette; **Done** closes the drawer.

Themes and custom colors are stored in your browser, not in the character XML. They do not affect
the calculation result.

## About

The **About** dialog shows the JRawr version, the original Rawr provenance, the WotLK fork and
snapshot attribution, the license and third-party notices, and a link to the companion exporter
addon.
