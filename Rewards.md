# 🎁 Rewards

> Configure commands that run when players find treasures — with rarity and preset support.

[🏠 Home](Home) | [📦 Collections](Collections) | [⚙️ Configuration](Configuration)

---

## 📌 Overview

Rewards run when players find treasures or complete collections.  
The current system supports multiple reward entry types, not just console commands.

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
| **COMMAND** | Run a server command |
| **ITEM** | Grant an item reward |
| **CHAT_MESSAGE** | Send a private formatted chat message |
| **CHAT_MESSAGE_BROADCAST** | Send a formatted broadcast-style chat message |

Treasure rewards are edited per treasure with `/ah rewards` or shift-right-click.  
Collection completion rewards are configured from the collection settings menu.

---

## ⌨️ Reward Content

Command rewards use standard Bukkit console commands. Chat and item rewards use the same placeholder replacer shown below.

### Supported Placeholders

| Placeholder | Replaced with |
|---|---|
| `%player%` | The player's name who found the treasure |
| `%prefix%` | The reward prefix value from config, or `[AdvancedHunt]` if no prefix is set |
| `%remaining_treasures%` | How many treasures this player has left to find |
| `%found_treasures%` | How many treasures this player has found |
| `%max_treasures%` | Total treasures in the collection |
| `%chance%` | The chance the item has configured |
| `%item%` | The reward item name *(only for item rewards)* |
| `\n` | Starts a new line |
| `&` | Converts color codes to `§` formatting |

### Examples

```yaml
give %player% diamond 1
eco give %player% 500
broadcast &6%player% &ffound a treasure! &7(%found_treasures%/%max_treasures%)
msg %player% &eOnly &6%remaining_treasures% &etreasure(s) left in this collection.
say Reward rolled at %chance% for %player%.
```

> ℹ️ The current reward placeholder replacer does **not** provide `%collection%`, `%found%`, or `%total%`.

---

## 🎲 Rarity System

Each reward has a configurable **rarity/chance** (percentage).  
When a player finds a treasure, a random roll determines which rewards they receive.  
You can have multiple rewards with different rarities on one treasure.

---

## 💾 Presets

Save a set of rewards as a **preset** and apply it quickly to multiple treasures.

- Created in the Rewards Menu GUI
- Preset names must be non-empty and unique for their preset type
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
