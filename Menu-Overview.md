# 📋 Menu Overview (v4.0.0)

> All in-game GUI menus and how to access them.

[🏠 Home](Home) | [📜 Commands](Commands)

---

## 🗂️ All Menus

| Menu | Command | Permission |
|---|---|---|
| Collection Editor | `/ah collection edit <n>` | `advancedhunt.admin.collection.editor` |
| Progress | `/ah progress` | `advancedhunt.progress` |
| Hint | `/ah hint` | `advancedhunt.hint` |
| Leaderboard | `/ah leaderboard` | `advancedhunt.leaderboard` |
| Rewards | `/ah rewards` *(look at a treasure)* | `advancedhunt.admin.rewards` |
| Place Items | `/ah placeitems` | `advancedhunt.admin.place_items` |
| Item List | `/ah list` | `advancedhunt.list` |

---

## 📖 Menu Descriptions

### Collection Editor
Configure everything about a collection: display name, icon, requirements, reward type, single-player-find mode, reset schedule, and enabled state. See [Collections](Collections).

### Progress Menu
Players see their found/total count per collection. Admins can optionally show coordinates of found treasures. See [Progress](progress).

### Hint Menu
Players complete a minigame (Reaction or Memory) to receive a coordinate hint pointing toward a nearby treasure. See [Hints](hint).

### Leaderboard Menu
Shows the top players ranked by found count for each collection. Paginated for large player counts. See [Leaderboard](leaderboard).

### Rewards Menu
Add, edit, and remove reward commands for individual treasures. Set rarities and create presets. See [Rewards](rewards).

### Place Items Menu
Save and manage custom block types as treasure presets. Includes support for custom player heads. Useful for themed hunts (Easter eggs, Christmas presents, etc.).

### Item List Menu
View all placed treasures in your current world with coordinates. Click to teleport. See who found each treasure. See [Item List](list).

---

## 🧭 Navigation

All menus use:
- **Back buttons** to return to previous menus
- **Next / Previous page** buttons for long lists
- **Click** to select, configure, or teleport

> ⚠️ All menu access is **command-only**. Renaming inventory containers does not open menus.
