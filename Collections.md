# 📦 Collections (v4.0.0)

> Collections are independent treasure hunt groups, each with their own settings, requirements, rewards, and leaderboard.

[🏠 Home](Home) | [⏰ Requirements](requirements) | [🎁 Rewards](rewards)

---

## 📌 What is a Collection?

A **collection** is a named set of placed treasures. Each collection:
- Has its own placed treasure locations
- Has its own per-player progress tracking
- Has its own leaderboard
- Can have its own time-based requirements (e.g. active only during Easter)
- Can have its own reset schedule
- Can be enabled or disabled independently

You can have as many collections as you want running at the same time.

---

## 🛠️ Managing Collections

### Create
```
/ah collection create <name>
```
Creates a new empty collection. The name will be used as the identifier everywhere.

### Rename
```
/ah collection rename <old-name> <new-name>
```

### Delete
```
/ah collection delete <name>
```
⚠️ This deletes the collection **and all associated player progress data**. This cannot be undone.

### Edit (GUI)
```
/ah collection edit <name>
```
Opens the collection editor GUI where you can configure all settings.

### Info
```
/ah collection info <name>
```
Shows the collection's internal UUID and basic details.

---

## ⚙️ Collection Editor GUI

Opened with `/ah collection edit <name>`. You can configure:

| Setting | Description |
|---|---|
| **Display Name** | The name shown to players in menus (supports color codes & hex) |
| **Icon** | The item shown in menus to represent this collection |
| **Enabled/Disabled** | Toggle without deleting the collection |
| **Requirements** | Time-based conditions for when the collection is active — see [Requirements](requirements) |
| **Reward Type** | Per-player (each finder gets rewards) or Global (fires once when anyone finds it) |
| **Single-Player-Find** | If enabled, each individual treasure can only be collected by one player |
| **Reset Schedule** | Automatic reset: daily, weekly, or on a specific date — see [Reset](reset) |

---

## 🎯 Placing Treasures

```
/ah place <collection-name>
```

While in place mode:
- **Right-click** any block to mark it as a treasure in this collection
- **Right-click** an already placed treasure to remove it
- Your inventory is saved and restored when you exit
- Exit by running `/ah place` again or using the exit item in your hotbar

---

## 👁️ Enabling & Disabling

Collections can be toggled on/off without deleting them.

- **Disabled** = treasures become **invisible to all players** (client-side hidden)
- Admins with `advancedhunt.treasure.bypass` can still see them
- Use `/ah bypass` to toggle admin visibility for testing

This is ideal for seasonal events that should only appear during certain dates — use [Requirements](requirements) to automate this.

---

## 💡 Tips

- Use descriptive names like `easter-2025`, `christmas`, `halloween`
- You can run multiple collections simultaneously (e.g. Easter + a permanent exploration hunt)
- Each collection's leaderboard is independent — players compete per-collection
