# Tools and Data

The **Tools** dialog contains the global data used by the item picker, comparison charts and
optimizer. These editors do not change the current character by themselves.

![Tools dialog](images/tools.png)

## Item filters

Item filters decide which items are relevant to the current model. They are used by the item
picker, comparison charts and the optimizer's **All relevant items** pool.

- The filter tree has **include** and **exclude** filters, with child filters under each group.
- A filter can be enabled or disabled. A child is only effective when its parents are enabled.
- Use the search box and the **All / On / Off** buttons to find filters.
- A filter can match a name pattern (Java regex), item level range, quality range, bind types,
  additive/regex options and model-specific item types.
- **+ New filter** and **+ New subfilter** create entries; select a filter to edit it.

## Gemming templates

Gemming templates describe socket-color gem choices for the current model.

- **Variants per item in charts** controls how many gemming variants the comparison chart may show
  per item; equipped and exact custom-pool gemmings are always kept.
- Templates can be filtered by red, yellow, blue and prismatic gem.
- Enabled templates supply gems to the optimizer's **Try all gem combinations** search and to the
  comparison charts.
- Some changes are saved with the character. Use **Save character** in the dialog if you want to
  keep template changes.

## Item costs

Item costs are used by the optimizer's **[Cost]** calculation and by constraints.

- Search for an item by name and enter its cost.
- An empty search lists items that already have a cost.
- **Reset all costs** sets every cost back to zero.

## Item editor

![Item editor, Add items tab](images/item-editor.png)

The item editor has two tabs: **Add items** and **Edit items**.

### Item source

The source strip selects where item lookups come from:

| Preset | URL template |
|---|---|
| Wowhead (WotLK) | `https://www.wowhead.com/wotlk/?item={id}&xml` |
| wotlkdb (AoWoW) | `https://wotlkdb.com/?item={id}&xml` |
| EvoWow | `https://wotlk.evowow.com/?item={id}&xml` |
| Custom URL | Any absolute `http(s)` URL containing `{id}` |

The item source is independent of the icon source in [[Settings and Appearance]]. Fetching items
requires network access to the selected source; custom sources are your responsibility.

### Add items

- Paste item IDs, one per line or separated by commas. Up to **50 IDs** are processed per batch.
- **Skip items already in the cache** avoids re-downloading cached items. Clear it to refresh
  fetched items.
- Click **Fetch items** and watch the result list. Failed fetches leave the cache unchanged.
- Result actions include **Undo**, **Refresh from source**, **Retry** and **Open in picker**,
  depending on the item's state.

Fetched items are stored in the item side-car (`jrawr.items.xml` in the user data directory). The
shipped `ItemCache.xml` is never modified.

### Edit items

- Search the local cache by name and filter by **Origin** (All, Base, Fetched, Custom) and **Slot**.
- Select an item to inspect its stats, source and origin.
- **Create custom copy** starts a custom item based on an existing one.
- **Edit item** opens a custom item for editing.
- **Open in picker** shows the item in the gear picker for its slot.
- **Refresh from source** re-downloads a fetched item.
- **Remove from cache** deletes a fetched or custom item that is not equipped or socketed.

Base items are shipped with JRawr and are read-only. Fetched and custom items can be equipped,
optimized and saved with a character. Custom item IDs use the reserved range **1,000,000 and
above**.

### Custom items

The custom item form supports:

- Identity: name, item level, quality, slot, type, faction, bind type, set name and icon path.
- Weapon damage, speed and damage type when the item is a weapon.
- Up to three sockets and socket bonus stats.
- Stat rows, required classes and special effects (trigger, duration, cooldown, chance, chance mode
  and stacks).

Nothing is saved until you press **Save custom item**. The form includes a live preview.
