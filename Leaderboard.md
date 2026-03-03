# 🏆 Leaderboard (v4.0.0)

> Per-collection leaderboard tracking top treasure hunters.

[🏠 Home](Home) | [🔄 Placeholders](Placeholders) | [⚙️ Configuration](Configuration)

---

## 🎮 Opening the Leaderboard

```
/ah leaderboard [collection]
```
Permission: `advancedhunt.leaderboard` (default: true for all players)

- Without `[collection]`: shows all collections to choose from
- With `[collection]`: opens that collection's leaderboard directly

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
%advancedhunt_player_name_1_<collection>%    → Name of #1 player
%advancedhunt_player_found_1_<collection>%   → Found count of #1 player
%advancedhunt_player_name_2_<collection>%    → Name of #2 player
%advancedhunt_rank_<collection>%             → Current player's rank
```

Replace `<collection>` with your exact collection name.

### Example Scoreboard Lines
```
&6Top Hunters - Easter
&f1. %advancedhunt_player_name_1_easter% &7- %advancedhunt_player_found_1_easter%
&f2. %advancedhunt_player_name_2_easter% &7- %advancedhunt_player_found_2_easter%
&f3. %advancedhunt_player_name_3_easter% &7- %advancedhunt_player_found_3_easter%
&eYour rank: &f#%advancedhunt_rank_easter%
```

---

## 💡 Tips

- Lower `cache-refresh-interval` (e.g. to `60`) for near-real-time scoreboards
- The leaderboard resets automatically when you use `/ah reset all <collection>`
- Each collection has a completely independent leaderboard
