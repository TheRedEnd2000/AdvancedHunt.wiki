# 📊 Progress

> Track how many treasures each player has found per collection.

[🏠 Home](Home) | [🔄 Placeholders](Placeholders)

---

## 🎮 Opening the Progress Menu

```
/ah progress <collection>
```
Permission: `advancedhunt.progress` (default: true for all players)

---

## 📋 What the Progress Menu Shows

- One collection per command invocation
- Found count vs. total for that collection (e.g. `12 / 25`)
- A stats item showing found count and completion percentage
- A treasure-by-treasure list using the `gui.progress.treasure.*` message keys
- The progress menu is currently **view-only**; clicking treasure entries does nothing

---

## 🔌 PlaceholderAPI

| Placeholder | Returns |
|---|---|
| `%advancedhunt_found_treasures_<collection>%` | Treasures found by this player |
| `%advancedhunt_max_treasures_<collection>%` | Total treasures in the collection |
| `%advancedhunt_remaining_count_<collection>%` | Remaining unfound treasures |
| `%advancedhunt_remaining_treasures_<collection>%` | Alias for `remaining_count` |

See [Placeholders](Placeholders) for the full list.

---

## 🔃 Resetting Progress

Admin command to reset one or all players:
```
/ah reset all
/ah reset collection <collection>
/ah reset player <player>
/ah reset player <player> <collection>
```
See [Reset](Reset) for full details.

---

## 💡 Tips

- Progress is stored per-player per-collection and persists across restarts
- Progress syncs in real time — removing a placed treasure reflects immediately
- Use placeholders in scoreboards so players can see their progress at a glance
