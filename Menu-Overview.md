# 📋 Menu Overview

> All in-game GUI menus and how to access them.

[🏠 Home](Home) | [📜 Commands](Commands)

---

## 🗂️ All Menus

| Menu | Command | Permission |
|---|---|---|
| Collection Editor | `/ah collection` or `/ah collection edit <n>` | see note below |
| Progress | `/ah progress <collection>` | `advancedhunt.progress` |
| Hint | `/ah hint` | `advancedhunt.hint` |
| Leaderboard | `/ah leaderboard <collection>` | `advancedhunt.leaderboard` |
| Rewards | `/ah rewards` *(look at a treasure)* | `advancedhunt.admin.rewards` |
| Place Items | `/ah placeitems` | `advancedhunt.admin.place_items` |
| Item List | `/ah list [collection]` | `advancedhunt.admin.list` |

> ℹ️ In 4.0.1, `/ah collection` uses `advancedhunt.admin.collection.editor`, while `/ah collection edit <n>` uses `advancedhunt.admin.collection.edit`.

---

## 📖 Menu Descriptions

### Collection Editor
Configure everything about a collection: display name, icon, requirements, reward type, single-player-find mode, reset schedule, and enabled state. See [Collections](Collections).

### Progress Menu
Players see their found/total count for one collection and a treasure-by-treasure view. See [Progress](Progress).

### Hint Menu
Players complete a minigame (Reaction or Memory) to receive a coordinate hint pointing toward a nearby treasure. See [Hint System](Hint).

### Leaderboard Menu
Shows the top players ranked by found count for each collection. Paginated for large player counts. See [Leaderboard](Leaderboard).

### Rewards Menu
Add, edit, and remove reward commands for individual treasures. Set rarities and create presets. See [Rewards](Rewards).

### Place Items Menu
Save and manage custom block types as treasure presets. Includes support for custom player heads and ItemsAdder content. Useful for themed hunts (Easter eggs, Christmas presents, etc.). See [Place Items](Place-Items).

### Item List Menu
View placed treasures for a collection with coordinates. Left-click to teleport, right-click to see who found it, and shift-left to edit rewards. See [Item List](List).

---

## 🧭 Navigation

All menus use:
- **Back buttons** to return to previous menus
- **Next / Previous page** buttons for long lists
- **Click** to select, configure, or teleport

> ⚠️ All menu access is **command-only**. Renaming inventory containers does not open menus.
