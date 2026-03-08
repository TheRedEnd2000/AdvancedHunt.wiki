# PlaceholderAPI

AdvancedHunt registers its PlaceholderAPI expansion automatically when PlaceholderAPI is installed.

## Global Placeholders

| Placeholder | Description |
| --- | --- |
| `%advancedhunt_found_count%` | Total number of treasures the player has found across all collections. |
| `%advancedhunt_collection_size%` | Total number of collections on the server. |

## Collection Placeholders

Replace `<collection>` with a collection UUID or a collection name. UUIDs are preferred because names can be ambiguous when underscores are involved.

| Placeholder | Description |
| --- | --- |
| `%advancedhunt_max_treasures_<collection>%` | Total treasures in the collection. |
| `%advancedhunt_found_treasures_<collection>%` | Number of treasures the player has found in the collection. |
| `%advancedhunt_remaining_count_<collection>%` | Number of treasures the player still has left to find in the collection. |
| `%advancedhunt_remaining_treasures_<collection>%` | Alias for `remaining_count`. |

Examples:

```text
%advancedhunt_max_treasures_halloween_2026%
%advancedhunt_found_treasures_2c412ec1-60f1-4cc7-97a1-38e7a0c5a5cb%
```

## Treasure Placeholder

Replace `<treasure_id>` with the treasure UUID.

| Placeholder | Description |
| --- | --- |
| `%advancedhunt_has_found_<treasure_id>%` | Returns `true` or `false`. Returns `invalid_id` when the UUID is malformed. |

## Leaderboard Placeholders

Replace `<collection>` with a collection UUID or name and `<rank>` with a numeric rank.

| Placeholder | Description |
| --- | --- |
| `%advancedhunt_leaderboard_name_<collection>_<rank>%` | Player name at the requested rank. |
| `%advancedhunt_top_player_<collection>_<rank>%` | Alias for `leaderboard_name`. |
| `%advancedhunt_leaderboard_score_<collection>_<rank>%` | Score at the requested rank. |
| `%advancedhunt_top_score_<collection>_<rank>%` | Alias for `leaderboard_score`. |

Examples:

```text
%advancedhunt_leaderboard_name_halloween_2026_1%
%advancedhunt_top_score_2c412ec1-60f1-4cc7-97a1-38e7a0c5a5cb_3%
```

## Migration Note For Older Setups

The current plugin does not support the old legacy placeholders such as:

- `%advancedhunt_selected_collection%`
- `%advancedhunt_max_treasures%`
- `%advancedhunt_found_treasures%`
- `%advancedhunt_player_name_<rank>%`

Those belong to the legacy plugin line only.
