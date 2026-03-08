# Menu System Guide

The modern AdvancedHunt workflow is menu-driven. Most administration happens inside the collection editor and its linked menus.

## Main Entry Points

- `/advancedhunt collection` opens the collection editor.
- `/advancedhunt list [collection]` opens the treasure list.
- `/advancedhunt rewards` opens reward preset management.
- `/advancedhunt placeitems` opens place-item preset management.
- `/advancedhunt hint` opens the player hint flow.

## Common Navigation

Most menus include:

- Previous and next page buttons for paged lists
- A back button to return to the parent menu
- A close button
- Context items that explain the current collection, treasure, or preset

Click behavior is menu-specific. Always read the item lore in game because some menus use left click, right click, shift click, or hotbar shortcuts differently.

## Menu Map

### [Collection menu](collection)

Create collections and open collection settings.

### [Treasure list menu](list)

Browse placed treasures, teleport to them, open reward editing, and view who found a treasure.

### [Progress menu](progress)

Shows a player's found and unfound treasure progress for a chosen collection.

### [Requirements menu](requirements)

Edits ACT availability rules for a collection.

### [Rewards menu](rewards)

Manages collection rewards, treasure rewards, and reward presets.

### [Settings menu](settings)

Documents the collection-level settings exposed from the collection editor.

### [Reset menu](reset)

Configures the per-collection progress reset cron schedule.

### [Hint menu](hint)

Explains the hint minigame flow and cooldown behavior.

### [Leaderboard menu](leaderboard)

Shows the per-collection ranking view.

## Related Admin Workflows

Two important admin workflows are adjacent to the menu system even though they are not normal player menus:

- Place mode, started with `/advancedhunt place <collection>`
- Place mode workflow, documented in [Place mode](../Placing)
- Place-item preset management, opened with `/advancedhunt placeitems` and documented in [Place item presets](../PlaceItems)
