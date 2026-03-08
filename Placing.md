# Place Mode

Use `/advancedhunt place <collection>` to enter place mode for a specific collection.

## Entering And Leaving Place Mode

- `/advancedhunt place <collection>` starts place mode for that collection.
- `/advancedhunt place` turns place mode off when you are already in it.
- If you run `/advancedhunt list` with no collection while place mode is active, the plugin uses the active place-mode collection to open the treasure list.

## What Happens In Place Mode

### Placing a valid block

When you place a valid block or supported custom block item while place mode is active, the plugin creates a treasure at that location for the active collection.

Newly placed treasures inherit the collection's default treasure reward preset when one is configured.

### Breaking an existing treasure

If you break a block that is already registered as a treasure while in place mode, the plugin deletes that treasure.

### Breaking a non-treasure block

If you try to break a normal block while in place mode, the plugin cancels the break and plays the place-mode break-denied feedback.

### Collecting a treasure while placing

Players cannot collect treasures while they are in place mode. The plugin blocks treasure collection and plays the place-mode collect-denied feedback.

## Recommended Workflow

1. Prepare your reusable block presets in [Place item presets](PlaceItems).
2. Run `/advancedhunt place <collection>`.
3. Place treasures into the world.
4. Use `/advancedhunt list` or `/advancedhunt list <collection>` to review the result.
5. Run `/advancedhunt place` to leave place mode.

## Related Pages

- [Place item presets](PlaceItems)
- [Treasure list menu](menus/list)
- [Collection menu](menus/collection)
