# 🔄 Placeholders
> PlaceholderAPI integration for scoreboards, chat, holograms, and more.
[🏠 Home](Home) | [⚙️ Configuration](Configuration)
---
## 📋 Requirements
- **[PlaceholderAPI](https://modrinth.com/plugin/placeholderapi)** must be installed and enabled
- Placeholders work in any plugin that supports PlaceholderAPI (scoreboards, chat plugins, holograms, etc.)
---
## 🧩 Placeholder Format
```
%advancedhunt_<type>%
%advancedhunt_<type>_<collection>%
%advancedhunt_<type>_<collection>_<rank>%
```
Replace `<collection>` with the collection UUID (preferred) or collection name.  
Replace `<rank>` with a number like `1`, `2`, `3`, etc.  
Replace `<type>` with the below listed types like `found_count`, `collection_size`, etc.

> 💡 **UUID vs. Name:** UUIDs are recommended to avoid ambiguity with collection names containing underscores.  
>  You can recive the UUID of a collection with `/ah collection info <collection>`
---
## 👤 Player Placeholders
| Placeholder | Returns |
|---|---|
| `%advancedhunt_found_count%` | Total found treasures across all collections |
| `%advancedhunt_collection_size%` | Total number of collections |
| `%advancedhunt_has_found_<treasure_id>%` | `true` / `false` whether player found a specific treasure |
| `%advancedhunt_found_treasures_<collection>%` | Number of treasures found by this player in a collection |
| `%advancedhunt_max_treasures_<collection>%` | Total treasures in the collection |
| `%advancedhunt_remaining_count_<collection>%` | Remaining treasures not yet found |
| `%advancedhunt_remaining_treasures_<collection>%` | Alias for `remaining_count` |

### Examples
```
%advancedhunt_found_count%                        → 37
%advancedhunt_collection_size%                    → 4
%advancedhunt_has_found_<treasure_uuid>%          → true
%advancedhunt_found_treasures_easter%             → 12
%advancedhunt_max_treasures_easter%               → 25
%advancedhunt_remaining_count_easter%             → 13
%advancedhunt_remaining_treasures_easter%         → 13
```
---
## 🏆 Leaderboard Placeholders
Useful for scoreboards, holograms, or signs showing the top players.

| Placeholder | Returns |
|---|---|
| `%advancedhunt_leaderboard_name_<collection>_<rank>%` | Name of the player at rank N |
| `%advancedhunt_top_player_<collection>_<rank>%` | Alias for `leaderboard_name` |
| `%advancedhunt_leaderboard_score_<collection>_<rank>%` | Score of the player at rank N |
| `%advancedhunt_top_score_<collection>_<rank>%` | Alias for `leaderboard_score` |

### Examples
```
%advancedhunt_leaderboard_name_easter_1%    → Steve
%advancedhunt_leaderboard_score_easter_1%   → 25
%advancedhunt_top_player_easter_2%          → Alex
%advancedhunt_top_score_easter_2%           → 23
```
---
## 💡 Tips
- If a placeholder returns empty or `null`, configure the fallback text in the language file
- Collection names are **case-sensitive** — use exactly the name you set in `/ah collection create`
- UUIDs can be found via `/ah collection info <collection>` and are the preferred identifier format
- Leaderboard placeholders read from the leaderboard cache — update frequency is controlled by `cache-refresh-interval` in `config.yml`
