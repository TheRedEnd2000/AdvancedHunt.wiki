# 📊 Progress (v4.0.0)

> Track how many treasures each player has found per collection.

[🏠 Home](Home) | [🔄 Placeholders](Placeholders)

---

## 🎮 Opening the Progress Menu

```
/ah progress [collection]
```
Permission: `advancedhunt.progress` (default: true for all players)

- Without `[collection]`: shows all collections with found/total counts
- With `[collection]`: opens that collection's detailed progress view

---

## 📋 What the Progress Menu Shows

- All collections the player has progress in
- Found count vs. total for each collection (e.g. `12 / 25`)
- Color-coded completion state (in-progress vs. completed)
- Optionally: coordinates of each found treasure

---

## ⚙️ Coordinate Display

Players can optionally see the coordinates of treasures they have already found.  
This is configured in the collection editor or config:

> **Note:** This setting may be toggled per-collection in the GUI.

---

## 🔌 PlaceholderAPI

| Placeholder | Returns |
|---|---|
| `%advancedhunt_found_<collection>%` | Treasures found by this player |
| `%advancedhunt_total_<collection>%` | Total treasures in the collection |
| `%advancedhunt_remaining_<collection>%` | Remaining unfound treasures |
| `%advancedhunt_rank_<collection>%` | This player's leaderboard rank |

---

## 🔃 Resetting Progress

Admin command to reset one or all players:
```
/ah reset <player|all> <collection|all>
```
See [Reset](reset) for full details.

---

## 💡 Tips

- Progress is stored per-player per-collection and persists across restarts
- Progress syncs in real time — removing a placed treasure reflects immediately
- Use placeholders in scoreboards so players can see their progress at a glance
