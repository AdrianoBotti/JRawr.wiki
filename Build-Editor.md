# Build Editor

The **Build** screen is where you define a character and equip it. It has a persistent top bar, a
character identity strip, four editor tabs and an **Advanced** menu.

![Build editor, Gear tab](images/build-gear.png)

## Top bar

- **Build / Optimize**: switch between editing a character and running the optimizer.
- **Character name**: the name of the current character. A dot after the name means there are
  unsaved changes.
- **Character menu**: **New**, **Open…**, **Import…**, **Save**, **Save As…** and **Download XML**.
  See [[Files and Import]].
- **About**: version, provenance, credits and license information.
- **Tools**: item filters, gemming templates, item costs and the item editor.
- **Appearance**: color themes and custom palette editing.
- **Settings**: calculation modes and item icon source.

## Character identity

The identity strip at the top of the Build card sets the character name, race, class/model and
professions.

- **Class / model** selects the theorycrafting model. Choose it before entering gear; the available
  stats, talents, glyphs, buffs and options depend on the model.
- **Primary profession** and **Secondary profession** affect profession-gated items and enchants.
- The level is shown on the avatar. JRawr targets level 80 WotLK 3.3.5a characters.

## Tabs

| Tab | Purpose |
|---|---|
| **Gear** | Equip items, gems and enchants, and inspect stats |
| **Talents** | Spend talent points and manage saved specs |
| **Glyphs** | Choose three major and three minor glyphs |
| **Buffs** | Enable raid buffs and debuffs |

The **Advanced** menu next to the tabs opens **Model options**, **Boss / encounter** and **Item
pool** dialogs.

## Gear tab

The Gear tab shows the paper doll, the current stats, set bonuses and the overall rating.

- **Average item level** summarizes equipped gear.
- **Set bonuses** lists active item sets and their active piece bonuses.
- **Gear options**:
  - **Enforce gem requirements** requires socketed gems to match their socket colors when a meta
    gem is equipped.
  - **Blacksmithing sockets** adds the extra Waist, Wrist and Hands sockets.
- Each slot shows the item icon, name, item level and socket count.
  - Click the item to open the **item picker**.
  - Click the scroll button to choose an **enchant**.
  - Click a gem socket to choose a **gem**.
  - Click the chart button to open the comparison chart for that slot.
  - Click **×** to remove the item.
- The center **Stats** panel shows base and derived stats. Use **Advanced stats** for the full list.

### Item picker

![Item picker](images/item-picker.png)

- **Item pool**: choose **Model relevant** items or **All cached items**.
- **Sort**: rating, name or item level.
- **Search by name**: filters the list as you type.
- The rating delta is shown against the currently equipped item. Click an item to equip it.
- **Add item** opens the item editor, where you can fetch items by ID or create custom items.
- **Open chart** opens the full comparison chart for the slot.

### Gems and enchants

- The gem picker lists gems suitable for the selected socket. Off-color gems are marked and may
  leave the socket bonus inactive. Choose the **×** entry to clear a socket.
- The enchant picker lists enchants for the slot. Profession-gated enchants follow the setting in
  [[Settings and Appearance]]. Choose the **×** entry to remove an enchant.

### Rating and stats

The rating strip shows the model's overall rating and its sub-points, for example DPS or HPS. A
character that is missing required items or options shows **Incomplete character** with the reason.
A calculation failure shows the error instead of a rating.

## Talents

![Talents tab](images/build-talents.png)

- **Left-click** a talent to learn it; **right-click** or **Shift+click** to unlearn it.
- Hover a talent to see its current rank, next-rank effect and requirements.
- A talent can require points in its tree or a maximum-rank prerequisite.
- **Reset talents** clears the current build.
- **Specs…** opens the talent spec library.

The spec library can save the current build, apply a saved spec, include or exclude a spec from the
optimizer's talent search, and rename or delete custom specs. Applying a spec can also apply its
stored glyphs.

## Glyphs

![Glyphs tab](images/build-glyphs.png)

Choose up to three **major** and three **minor** glyphs. Click a glyph in the list to socket it;
click a socketed glyph to remove it. **Reset glyphs** clears all glyph slots.

## Buffs

![Buffs tab](images/build-buffs.png)

Buffs and debuffs are grouped. Usually only one buff from each group can be active; clicking a
selected buff removes it. Some entries are locked because JRawr manages them automatically or
because they require their base buff. **Collapse all** folds the groups, and **Reset buffs** clears
your selections.

## Advanced options

### Model options

Model options contain the simulation setup for the current model: rotation choices, fight duration,
target count, proc assumptions and other model-specific settings. Named option sets can be saved,
switched, added and deleted. Changing these options recalculates the character.

### Boss / encounter

Choose a canonical boss preset or define an encounter manually:

- Encounter name, content tier, instance and version.
- Vitals and timers: level, armor, health, berserk timer, speed-kill timer, invulnerability time,
  player and healer/tank counts.
- Positioning and execute range: melee/ranged in-back time and time below 35% or 20% health.
- Resistances and mechanics.
- Target groups and boss attacks or DoTs for models that use them.

Model-specific restrictions are shown in the dialog. If a model does not use target groups or boss
attacks, those sections say so.

### Item pool

The item pool is the custom list used by the **Custom item pool** mode in [[Optimizer]] and by the
**Custom Item Pool** button in [[Charts]]. Manage it with the **Item pool…** entry.

## Saving

The unsaved-changes dot is a reminder, not an autosave. Use **Character → Save** or **Save As…** to
write a character XML file, or **Download XML** to save a copy through the browser. See
[[Files and Import]].
