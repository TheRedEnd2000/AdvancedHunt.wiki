# 🏆 Leaderboard

> Per-collection leaderboard tracking top treasure hunters.

[🏠 Home](Home) | [🔄 Placeholders](Placeholders) | [⚙️ Configuration](Configuration)

---

## 🎮 Opening the Leaderboard

```
/ah leaderboard <collection>
```
Permission: `advancedhunt.leaderboard` (default: true for all players)

The collection argument is required in the current command handler.

---

## ⚙️ Configuration (`config.yml`)

```yaml
leaderboard:
  display-limit: 100          # Max entries per collection in the GUI
  cache-refresh-interval: 300 # Seconds between leaderboard cache refreshes
```

| Key | Default | Description |
|---|---|---|
| `display-limit` | `100` | Max player entries shown in the GUI |
| `cache-refresh-interval` | `300` | How often the cache updates (in seconds). Lower = more frequent but more CPU. |

---

## 🔌 PlaceholderAPI Integration

Use these placeholders in scoreboards, holograms, or signs:

```
%advancedhunt_leaderboard_name_<collection>_<rank>%   → Name of the player at that rank
%advancedhunt_leaderboard_score_<collection>_<rank>%  → Score at that rank
%advancedhunt_top_player_<collection>_<rank>%         → Alias for leaderboard_name
%advancedhunt_top_score_<collection>_<rank>%          → Alias for leaderboard_score
```

Replace `<collection>` with your exact collection name or collection UUID.  
Replace `<rank>` with `1`, `2`, `3`, etc.

### Example Scoreboard Lines
```
&6Top Hunters - Easter
&f1. %advancedhunt_leaderboard_name_easter_1% &7- %advancedhunt_leaderboard_score_easter_1%
&f2. %advancedhunt_leaderboard_name_easter_2% &7- %advancedhunt_leaderboard_score_easter_2%
&f3. %advancedhunt_top_player_easter_3% &7- %advancedhunt_top_score_easter_3%
```

> ℹ️ The current PlaceholderAPI expansion does **not** provide a dedicated personal rank placeholder.

---

## 💡 Tips

- Lower `cache-refresh-interval` (e.g. to `60`) for near-real-time scoreboards
- The leaderboard reflects reset progress after commands like `/ah reset collection <collection>` or `/ah reset all`
- Each collection has a completely independent leaderboard
