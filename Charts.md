# Charts

The **Charts** pane sits next to the Build editor and rates alternatives for the current character.
It reloads when gear, gems, enchants, talents, glyphs or buffs change.

![Charts pane, Items view](images/charts.png)

## Opening and resizing

- Charts load automatically with the Build screen.
- Click the chart button on a gear slot to focus that slot.
- Use **Maximize** to fill the workspace and **Restore** to return to the side-by-side layout.

## Chart types

### Gear

| Chart | What it compares |
|---|---|
| **Items** | Item and gemming candidates for the selected slot |
| **Upgrades** | Upgrades across all selected slots, screened for the current build |
| **Enchants** | Enchant choices for a slot; the baseline is the item without an enchant |
| **Gems** | Gem choices, filtered by color |

### Build

| Chart | What it compares |
|---|---|
| **Talents** | The value of adding or changing talent ranks |
| **Glyphs** | Major and minor glyph choices |
| **Buffs** | The value of available buffs, filtered by group |

### Stats

| Chart | What it shows |
|---|---|
| **Relative Stats** | The relative value of stats for this character |
| **Stat Graph** | How the rating changes across a range of one base stat |

## Reading the list

Each row shows the candidate, its item level or gemming, the rating change, and a breakdown into
sub-points. Positive values are improvements; negative values are losses. The equipped item or
current choice is marked.

- **Equip** or **Add** applies the candidate to the character.
- **In use** marks the current item.
- The diamond button adds or removes that exact gemmed instance from the custom item pool.
- **Item filters** opens the global relevance and item-type filters.
- **Custom Item Pool** opens the list used by the optimizer.

## Controls

The available controls depend on the chart type:

- **Slot**: which gear slot to compare.
- **Candidates**: how many candidates to show, or **All**.
- **Reference**: compare against the absolute rating or against the equipped item.
- **Top per slot**: limit the number of results per slot in multi-slot views.
- **Sort**: order by overall rating, name or a sub-point such as DPS.
- **Find**: filter rows by item, gem, enchant, talent or stat name.
- **View**: switch Relative Stats between rows and a histogram.
- **Graph**: for Stat Graph, choose the calculation, base stat, displayed value and range.

Larger candidate lists take longer to compute. Use the candidate limit or the item filters when the
chart feels slow.

## Items versus Upgrades

- **Items** is focused on one slot. It is the right view when you are deciding what to equip in a
  specific slot.
- **Upgrades** scans the selected slots together and ranks the best upgrades. It is a quick way to
  find likely upgrades across the whole character, but it is not a full optimizer run.

For a full search that can change several slots, gems, enchants, talents, glyphs and consumables at
once, use [[Optimizer]].
