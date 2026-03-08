# Place Item Presets

Use `/advancedhunt placeitems` to manage reusable place-item presets.

## What This System Is For

Place-item presets define the actual block or custom item that admins can receive and place while building treasure hunts.

This is separate from place mode:

- Place mode decides which collection a placement belongs to.
- Place-item presets decide which block or item an admin is placing.

## Workflow Overview

### 1. Create a group

The first menu level is group-based. Groups are categories such as seasonal sets, furniture sets, or biome-specific treasure styles.

### 2. Add presets into a group

Inside a group, admins can add preset items. The plugin stores each preset with a name, group, and serialized item data.

### 3. Give a preset item to yourself

Left click on a preset to receive one copy of that item.

### 4. Manage a preset

Right click on a preset to open its action menu.

From there you can:

- Give the item again
- Delete the preset

### 5. Manage a group

Right click a group from the group list to open group actions.

From there you can:

- Rename the group
- Delete the group

## Item Rules

The preset system is intended for placeable blocks and supported custom block or furniture items.

If an item is not a valid placeable block, the plugin rejects it when giving or saving the preset.

## Relationship To Place Mode

A common admin flow is:

1. Create or choose a place-item preset.
2. Use `/advancedhunt place <collection>` to start place mode.
3. Take the preset item from the place-item menu.
4. Place it in the world for the active collection.

## Permissions

`advancedhunt.admin.place_items` is required for creating, renaming, deleting, and generally managing place-item presets.
