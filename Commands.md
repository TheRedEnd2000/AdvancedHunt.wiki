# 📜 Commands

> All available commands. See [Permissions](Permissions) for required permission nodes.

[🏠 Home](Home) | [🔑 Permissions](Permissions) | [⚙️ Configuration](Configuration)

---

## 🔤 Command Aliases

All commands work with any of these prefixes:

```
/advancedhunt
/ah
/ahunt
/treasure
/treasures
```

The primary command and aliases are configured in `config.yml` under `command.name`.  
The **first** value is the primary command. Changes require a server restart.

---

## 👤 Player Commands

| Command | Description | Permission |
|---|---|---|
| `/ah help` | Show available commands | `advancedhunt.help` |
| `/ah progress <collection>` | View your treasure hunting progress for one collection | `advancedhunt.progress` |
| `/ah hint` | Open the hint menu | `advancedhunt.hint` |
| `/ah leaderboard <collection>` | View a collection leaderboard | `advancedhunt.leaderboard` |

---

## 🛠️ Admin Commands

| Command | Description | Permission |
|---|---|---|
| `/ah place <collection>` | Enter place mode to add/remove treasures | `advancedhunt.admin.place` |
| `/ah place` | Exit your current place mode | `advancedhunt.admin.place` |
| `/ah list [collection]` | Open the treasure list for a collection or show collection choices | `advancedhunt.admin.list` |
| `/ah show <radius> <seconds>` | Show temporary marker armor stands at treasure locations | `advancedhunt.admin.show` |
| `/ah reload` | Reload the plugin configuration | `advancedhunt.admin.reload` |
| `/ah reset all` | Reset treasure progress for every player and collection | `advancedhunt.admin.reset` |
| `/ah reset collection <collection>` | Reset a whole collection | `advancedhunt.admin.reset` |
| `/ah reset player <player>` | Reset one player across all collections | `advancedhunt.admin.reset` |
| `/ah reset player <player> <collection>` | Reset one player in one collection | `advancedhunt.admin.reset` |
| `/ah bypass <on\|off>` | Enable or disable inactive-collection visibility for yourself | `advancedhunt.treasure.bypass` |
| `/ah rewards` | Open the rewards menu *(look at a treasure first)* | `advancedhunt.admin.rewards` |
| `/ah placeitems` | Open the place items menu | `advancedhunt.admin.place_items` |
| `/ah collection` | Open the collection editor overview | `advancedhunt.admin.collection.editor` |
| `/ah collection <create\|rename\|delete\|edit\|info>` | Manage collections | see [Permissions](Permissions) |
| `/ah migrate <mysql\|sqlite\|yaml> [--force] [--purge]` | Migrate data to another storage backend | `advancedhunt.admin.migrate` |

---

## 📝 Command Details

### `/ah place <collection>`
Enters **place mode** for the chosen collection. While in place mode:
- Place a block to mark it as a treasure for the specified collection
- Break an already placed treasure to remove it
- Exit place mode by running `/ah place` again

### `/ah list [collection]`
- With `[collection]`, opens that collection's list menu directly
- Without `[collection]`, the plugin uses your current place-mode collection if one is selected
- If no collection is selected, it prints the available collections and a hint message instead

### `/ah reset`
```
/ah reset all
/ah reset collection <collection>
/ah reset player <player>
/ah reset player <player> <collection>
```
Examples:
- `/ah reset all` — wipe all progress for all players and all collections
- `/ah reset collection easter` — reset the `easter` collection for everyone
- `/ah reset player Steve` — reset Steve across every collection
- `/ah reset player Steve easter` — reset Steve only in the `easter` collection

### `/ah show <radius> <seconds>`
Temporarily shows marker armor stands at treasure locations within `radius` blocks for `seconds` seconds.  
The command validates `radius` between `1` and `500`, and `seconds` between `1` and `300`.

### `/ah bypass <on|off>`
Enables or disables admin bypass for inactive collections.  
Use `on` while testing ACT rules or disabled collections, then switch it back `off`.

### `/ah collection`
| Subcommand | Description | Permission |
|---|---|---|
| `(none)` | Open the collection editor overview | `advancedhunt.admin.collection.editor` |
| `create <n>` | Create a new collection | `advancedhunt.admin.collection.create` |
| `rename <old> <new>` | Rename an existing collection | `advancedhunt.admin.collection.rename` |
| `delete <n>` | Delete a collection and all its data | `advancedhunt.admin.collection.delete` |
| `edit <n>` | Open the collection settings GUI | `advancedhunt.admin.collection.edit` |
| `info <n>` | View UUID and details of a collection | `advancedhunt.admin.collection.info` |

### `/ah migrate`
Migrates your current data to another storage backend.  
The **target** database is configured in `config.yml` under `migration.target`.

| Flag | Description |
|---|---|
| `--force` | Continue even if the target already contains data |
| `--purge` | Delete existing data in the **target** before migrating |
