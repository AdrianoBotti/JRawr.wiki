# Optimizer

The **Optimize** screen searches for a better setup: gear, gems, enchants, talents, glyphs and
consumables. It runs in the background on a clone of the character, so you can review the result
before applying it.

![Optimizer setup](images/optimizer.png)

## Before you start

- Finish the character in [[Build Editor]]: model, gear, talents, glyphs, buffs and model options.
- Choose the slots you are willing to change.
- Decide whether the search may use items you do not own, or only your custom item pool.

## Optimization target and gear

### Gear & pool tab

- **Calculation to optimize**: the rating the optimizer maximizes, usually the model's overall
  rating.
- **Slots to optimize**: select any combination of gear slots.
- **Item pool**:
  - **All relevant items** includes every item that fits the selected slots and passes the model
    and item filters, including items you may not own.
  - **Custom item pool** uses the list managed from [[Tools and Data]], [[Charts]] or the button
    below. If the pool has no usable items for the selected slots, the optimizer falls back to all
    relevant items.
- **Pool cap per slot**: limits the search to the highest-item-level items in each slot (25, 50 or
  100) or uses **All items**. A cap makes large searches faster and is useful for a first pass.
- **Gem and enchant search**:
  - **Try all gem combinations** searches every legal gemming of the selected items, not only the
    exact gemmings in the item pool.
  - **Try all enchants** treats every model-relevant enchant as a candidate.
  - **Use template gems** adds gems from enabled gemming templates to the search.
- **Manage custom item pool…** and **Manage gemming templates…** open the corresponding editors.

### Gear-only upgrade list

This is a separate, gear-focused search. It ranks items slot by slot and evaluates each item with
its best gems and enchant using the gem and enchant options above. It ignores talents, consumables
and cross-slot combinations.

- **Candidates per slot**: 5, 10, 25 or All.
- **Upgrade thoroughness**: Minimal (greedy), Quick or Balanced.
- **Find per-slot gear upgrades** runs the search and shows the result on the right.

### Evaluate one item

Use **Evaluate** to rate a single item without running the optimizer:

```text
itemId
itemId.gem1.gem2.gem3.enchant
```

A bare item ID uses the item's best gemming. A fully specified ID evaluates that exact gemmed
instance.

## Talents, glyphs and consumables

- **No talent search**: keep the current spec and glyphs for the gear run.
- **Best existing spec**: choose the highest-rated whole spec from the current spec and the valid
  specs in the talent library. The chosen spec's glyphs are applied, but talent points are not
  moved inside the spec.
- **Best spec plus point tweaks**: search specs and move talent points inside them. Glyphs follow
  the chosen spec and are not searched independently.
- **Run talents & glyphs only** runs the selected talent search with the current gear fixed.
- **Optimize food** and **Optimize elixirs/flasks** add consumables to the search. Mixology is
  included automatically for Alchemy. Chosen consumables are applied when you load the result.

Manage candidate specs with **Specs…** on the Talents tab in [[Build Editor]].

## Constraints

Add optional constraints to require a calculation to be at least (`≥`) or at most (`≤`) a value.
Constraints are saved with the character.

## Advanced

- **Search method**:
  - **Genetic algorithm** is the safer default; it evolves a population of gear sets.
  - **Simulated annealing** walks one set and accepts some worse moves early to escape local
    optima.
- **Greedy fallback**: the gem/enchant strategy for the direct single-slot upgrade pass. All
  combinations is the most thorough; single gem/enchant changes and greedy best gem/enchant are
  faster approximations. Simulated annealing does not use it.
- **Thoroughness**: higher levels give the search more effort and improve the odds of finding a
  better set, at the cost of time.
- **Performance**: enable or disable multithreading and set the optimizer thread count. Parallel
  evaluation is only used for models verified to produce identical results to a sequential run;
  other models stay single-threaded.

## Running a search

1. Configure the target and options.
2. Click **Start**. The search runs in the background.
3. Watch progress on the right. **Cancel** stops the run and leaves the character unchanged.
4. When the run finishes, review the score change, changed slots, consumables, talents and glyphs.
5. Choose **Load optimized** to apply the result, or **Keep existing** to leave the character as it
   was.

**Optimize again** starts a new run from the current setup.

## Results

The result view shows:

- The before → after score and the delta.
- The run settings used.
- Each changed gear slot with the before and after item.
- Added and removed consumables.
- Changed talents and glyphs, with the before and after talent splits.
- **Show talent strings** for the before and after talent specs.
- **Save as separate character** writes the optimized setup to a new XML file without changing the
  current character.

## Practical tips

- Start with **Minimal (greedy)** or **Quick** to find likely upgrades, then use a higher
  thoroughness for a final pass.
- Cap the pool per slot when using all relevant items; larger pools take longer.
- Use the custom item pool when the search should respect what is realistically available to you.
- Run the gear-only upgrade list first if you only want to know which items are worth chasing.
