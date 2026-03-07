# 🎁 Rewards

> Configure commands that run when players find treasures — with rarity and preset support.

[🏠 Home](Home) | [📦 Collections](Collections) | [⚙️ Configuration](Configuration)

---

## 📌 Overview

Rewards are **console commands** executed when a player finds a treasure.  
You can set individual rewards per treasure, or global rewards per collection.

---

## 🛠️ Opening the Rewards Menu

Option 1: Look directly at a placed treasure, then run:
```
/ah rewards
```
Permission: `advancedhunt.admin.rewards`

Option 2: Shift + Right-Click a treasure

---

## 🎯 Reward Types

| Type | Description |
|---|---|
| **Individual** | Executed for **each player** personally when they find the treasure |
| **Global** | Executed **once** when any player first finds the treasure (e.g. server announcement) |

---

## ⌨️ Reward Commands

Rewards are standard Bukkit console commands.

### Supported Placeholders

| Placeholder | Replaced with |
|---|---|
| `%player%` | The player's name who found the treasure |
| `%remaining_treasures%` | How many treasures this player has left to find |
| `%found_treasures%` | How many treasures this player has found |
| `%max_treasures%` | Total treasures in the collection |
| `%chance%` | The chance the item has configured |
| `%item%` | The item name from the reward (only for item rewards |
| `\\n` | Starts a new Line |
| `&` | Color und Hex coloring the messages |

### Examples

```yaml
give %player% diamond 1
eco give %player% 500
broadcast &6%player% &ffound a treasure in &e%collection%&f! (%found%/%total%)
titles send %player% title "&6Treasure Found!" subtitle "&7Keep exploring!"
```

---

## 🎲 Rarity System

Each reward has a configurable **rarity/chance** (percentage).  
When a player finds a treasure, a random roll determines which rewards they receive.  
You can have multiple rewards with different rarities on one treasure.

| Rarity | Chance | Example use |
|---|---|---|
| Common | 80–100% | Small money reward |
| Uncommon | 30–60% | Item reward |
| Rare | 5–15% | Large reward or unique item |

---

## 💾 Presets

Save a set of rewards as a **preset** and apply it quickly to multiple treasures.

- Created in the Rewards Menu GUI
- Preset name must be **more than 2 characters**
- Great for applying the same reward pool to all treasures in a collection

---

## 🚫 Blocked Commands

Dangerous commands are blocked by default via regex patterns in `config.yml`:

```yaml
rewards:
  command-blacklist:
    - "^([^:]+:)?op\\b"
    - "^([^:]+:)?execute\\b"
    - "^([^:]+:)?ban\\b"
    - "^([^:]+:)?luckperms\\b"
    # ... and more
  block-execution: true
```

- `block-execution: true` — blocks at runtime too (not just in the GUI)
- `block-execution: false` — only blocks adding them via GUI, still runs if already stored

---

## 💡 Tips

- Use **Individual** rewards for personal prizes like money or items
- Use **Global** rewards for server-wide announcements or one-time events
- Combine multiple rarities to create exciting reward variance
- Use presets to keep reward setups consistent across many treasures
