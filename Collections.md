# 📦 Collections

> Collections are independent treasure hunt groups, each with their own settings, requirements, rewards, and leaderboard.

[🏠 Home](Home) | [⏰ Requirements](Requirements) | [🎁 Rewards](Rewards)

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
⚠️ This deletes the collection and its placed treasures. This cannot be undone.

### Edit (GUI)
```
/ah collection edit <name>
```
Opens the collection editor GUI where you can configure all settings.

### Open Editor Overview
```
/ah collection
```
Opens the collection overview menu without selecting a collection first.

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
| **Rename** | Change the collection name |
| **Enabled/Disabled** | Toggle the collection on or off |
| **Single-Player-Find** | Decide whether a treasure can only be claimed by one player |
| **Completion Rewards** | Rewards granted when a player completes the collection |
| **ACT Rules** | Availability rules built from date range, duration, and cron schedule — see [Requirements](Requirements) |
| **Progress Reset Cron** | Automatic progress reset schedule stored as a cron expression — see [Reset](Reset) |
| **Default Treasure Reward Preset** | Apply a default reward preset to new treasures in the collection |
| **Override Treasure Rewards** | Bulk-apply a treasure reward preset to existing treasures |
| **Hide When Not Available** | Hide treasures when the collection is disabled or unavailable |

---

## 🎯 Placing Treasures

```
/ah place <collection-name>
```

While in place mode:
- **Place** any block to mark it as a treasure in this collection
- **Break** an already placed treasure to remove it
- Exit by running `/ah place` again or using the exit item in your hotbar

---

## 👁️ Enabling & Disabling

Collections can be toggled on/off without deleting them.

- **Disabled** stops the collection from being available
- Client-side hiding is controlled by **Hide When Not Available**
- Admins with `advancedhunt.treasure.bypass` can still see hidden treasures after using `/ah bypass on`
- Use `/ah bypass on` while testing, then `/ah bypass off` to restore normal visibility

This is ideal for seasonal events that should only appear during certain dates — use [Requirements](Requirements) to automate this.

---

## 💡 Tips

- Use descriptive names like `easter-2025`, `christmas`, `halloween`
- You can run multiple collections simultaneously (e.g. Easter + a permanent exploration hunt)
- Each collection's leaderboard is independent — players compete per-collection
