# 📝 Item List (v4.0.0)

> View and manage all placed treasures with coordinates and finder info.

[🏠 Home](Home) | [📜 Commands](Commands) | [🔑 Permissions](Permissions)

---

## 🎮 Opening the List

```
/ah list [collection]
```
Permission: `advancedhunt.list` (default: op)

- Without `[collection]`: lists treasures across all collections in the current world
- With `[collection]`: filters to that collection

---

## 📋 What the List Shows

| Info | Permission Required |
|---|---|
| Treasure coordinates (X, Y, Z) | `advancedhunt.list` |
| World name | `advancedhunt.list` |
| Collection name | `advancedhunt.list` |
| Which players found it | `advancedhunt.admin.view_finders` |
| Teleport button | `advancedhunt.admin.teleport` |

---

## 🔍 Features

- **Paginated** — long lists use Next/Previous page buttons
- **Real-time** — placing or removing a treasure updates the list immediately
- **World-filtered** — only shows treasures in the world you are currently in
- **Teleport** — click a treasure entry to teleport directly to it (requires `advancedhunt.admin.teleport`)

---

## 💡 Tips

- Use this to quickly audit treasure placements before an event launch
- The teleport feature makes it easy to inspect or remove specific treasures
- Combine with `/ah show` to visually highlight treasures in the world
