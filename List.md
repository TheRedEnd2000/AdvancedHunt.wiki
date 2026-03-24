# 📝 Item List

> View and manage all placed treasures with coordinates and finder info.

[🏠 Home](Home) | [📜 Commands](Commands) | [🔑 Permissions](Permissions)

---

## 🎮 Opening the List

```
/ah list [collection]
```
Permission: `advancedhunt.admin.list`

- With `[collection]`: opens that collection's list menu directly
- Without `[collection]`: opens your current place-mode collection if one is selected
- If no collection is selected, the plugin prints available collections and a hint message instead

---

## 📋 What the List Shows

| Info | Permission Required |
|---|---|
| Treasure coordinates (X, Y, Z) | `advancedhunt.admin.list` |
| World name | `advancedhunt.admin.list` |
| Collection name | `advancedhunt.admin.list` |
| Which players found it | `advancedhunt.admin.view_finders` |
| Left-click teleport | `advancedhunt.admin.teleport` |
| Shift-left rewards editor | `advancedhunt.admin.rewards` |

---

## 🔍 Features

- **Paginated** — long lists use Next/Previous page buttons
- **Current snapshot** — the menu reflects treasure data when it is opened
- **Left-click teleport** — jump directly to a treasure (requires `advancedhunt.admin.teleport`)
- **Right-click finder view** — open the "Who Found" menu (requires `advancedhunt.admin.view_finders`)
- **Shift-left rewards** — open the treasure rewards menu from the list (requires `advancedhunt.admin.rewards`)

---

## 💡 Tips

- Use this to quickly audit treasure placements before an event launch
- The teleport feature makes it easy to inspect or remove specific treasures
- Combine with `/ah show` to visually highlight treasures in the world
