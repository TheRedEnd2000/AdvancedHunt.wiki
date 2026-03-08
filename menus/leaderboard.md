# Leaderboard Menu

Use `/advancedhunt leaderboard <collection>` to open the leaderboard for one collection.

## Scope

The modern plugin uses collection-specific leaderboards. There is no global all-collections leaderboard command in the current command surface.

## What The Menu Shows

- Ranked player entries for the chosen collection
- Score values based on treasures found
- The player's own position section
- Paged output when the collection has many participants

## Config Interaction

- `leaderboard.display-limit` caps how many entries are shown in the GUI.
- `leaderboard.cache-refresh-interval` controls how often cached leaderboard data refreshes.

## Related Features

- PlaceholderAPI exposes collection-specific leaderboard placeholders.
- The [Progress menu](progress) gives per-player detail, while this menu focuses on ranking.
