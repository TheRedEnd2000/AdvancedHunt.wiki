# Collection Menu

Use `/advancedhunt collection` to open the collection editor.

## Purpose

This is the main admin hub for AdvancedHunt. From here you can create collections and open all collection-specific workflows.

## What You Manage Here

- Create collections
- Open a collection for editing
- Rename collections through the command system
- Enable or disable a collection
- Open the ACT requirements editor
- Open the progress reset schedule editor
- Open collection reward configuration
- Set default treasure reward presets
- Apply preset overrides to existing treasures
- Configure single-finder and deletion handling behavior

## Important Settings In The Collection Editor

### Enabled state

Controls whether the collection can currently be used, independent of ACT rule availability.

### ACT rules

Opens the availability rule editor. See [Requirements menu](requirements).

### Progress reset

Opens the reset cron editor for this collection only. See [Reset menu](reset).

### Rewards

Opens collection reward editing and reward preset controls. See [Rewards menu](rewards).

### Single-finder behavior

Controls whether one player claiming a treasure prevents other players from claiming it.

### Delete handling

Controls how treasure removal is handled for the collection.

### Hide when not available

This is a real persisted visibility toggle. When enabled, the plugin refreshes treasure visibility so treasures are hidden while the collection is unavailable.

### Hide-after-found

The UI currently exposes this as an in-development option. Do not rely on it as a finished production feature yet.

## Related Commands

```text
/advancedhunt collection
/advancedhunt collection create <name>
/advancedhunt collection edit <name>
/advancedhunt collection rename <oldName> <newName>
/advancedhunt collection delete <name>
/advancedhunt collection info <name>
```

## Recommended Flow

1. Create the collection.
2. Configure ACT rules if the collection is time-limited.
3. Configure reset behavior if progress should recur.
4. Set collection rewards and default treasure reward presets.
5. Enter place mode and populate the world.
