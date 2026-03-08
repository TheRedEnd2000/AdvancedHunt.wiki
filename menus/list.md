# Treasure List Menu

Use `/advancedhunt list <collection>` to open the treasure list directly.

If you run `/advancedhunt list` without a collection, the command only opens the menu when your current place-mode context already has a selected collection. Otherwise, it prints the available collections in chat.

## Purpose

This menu is the main inspection view for already placed treasures in a collection.

## What The List Shows

- Treasure entries for the selected collection
- Paging controls for large collections
- Collection context
- Treasure-specific actions for management and review

## Common Admin Actions

### Teleport to a treasure

The menu supports teleport-oriented review so admins can quickly inspect placements in the world.

### View who found a treasure

The menu links into the finder view for a treasure. This is the workflow behind the `advancedhunt.admin.view_finders` permission.

### Edit treasure rewards

You can jump from a treasure entry into treasure-specific reward editing.

### Open the treasure action menu

On platforms or setups such as Bedrock via Geyser, the plugin may use an action-style fallback menu instead of relying on the exact same click pattern as Java clients.

## Operational Notes

- This page is for existing placed treasures, not for place-item presets.
- Use `/advancedhunt placeitems` to manage reusable place-item groups.
- Use `/advancedhunt place <collection>` to enter or exit place mode.

## Typical Workflow

1. Open the treasure list for a collection.
2. Review placements and teleport where needed.
3. Inspect finders when a report or dispute needs verification.
4. Open treasure rewards for one-off adjustments.
