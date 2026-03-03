# 🔄 Placeholders (v4.0.0)

> PlaceholderAPI integration for scoreboards, chat, holograms, and more.

[🏠 Home](Home) | [⚙️ Configuration](Configuration)

---

## 📋 Requirements

- **[PlaceholderAPI](https://modrinth.com/plugin/placeholderapi)** must be installed and enabled
- Placeholders work in any plugin that supports PlaceholderAPI (scoreboards, chat plugins, holograms, etc.)

---

## 🧩 Placeholder Format

```
%advancedhunt_<type>_<collection>%
%advancedhunt_<type>_<rank>_<collection>%
```

Replace `<collection>` with your exact collection name (case-sensitive).  
Replace `<rank>` with a number like `1`, `2`, `3`, etc.

---

## 👤 Player Placeholders

| Placeholder | Returns |
|---|---|
| `%advancedhunt_found_<collection>%` | Number of treasures found by this player |
| `%advancedhunt_total_<collection>%` | Total treasures in the collection |
| `%advancedhunt_remaining_<collection>%` | Remaining treasures not yet found |
| `%advancedhunt_rank_<collection>%` | This player's leaderboard rank |
| `%advancedhunt_score_<collection>%` | This player's score |

### Examples
```
%advancedhunt_found_easter%       → 12
%advancedhunt_total_easter%       → 25
%advancedhunt_remaining_easter%   → 13
%advancedhunt_rank_easter%        → 3
```

---

## 🏆 Leaderboard Placeholders

Useful for scoreboards, holograms, or signs showing the top players.

| Placeholder | Returns |
|---|---|
| `%advancedhunt_player_name_<rank>_<collection>%` | Name of the player at rank N |
| `%advancedhunt_player_found_<rank>_<collection>%` | Found count of the player at rank N |

### Examples
```
%advancedhunt_player_name_1_easter%    → Steve
%advancedhunt_player_found_1_easter%   → 25
%advancedhunt_player_name_2_easter%    → Alex
%advancedhunt_player_found_2_easter%   → 23
```

---

## 💡 Tips

- If a placeholder returns empty or `null`, configure the fallback text in the language file
- Collection names are **case-sensitive** — use exactly the name you set in `/ah collection create`
- Leaderboard placeholders read from the leaderboard cache — update frequency is controlled by `cache-refresh-interval` in `config.yml`
