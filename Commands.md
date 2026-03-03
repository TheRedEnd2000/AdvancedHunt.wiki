# 📜 Commands (v4.0.0)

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
| `/ah progress [collection]` | View your treasure hunting progress | `advancedhunt.progress` |
| `/ah hint` | Open the hint menu | `advancedhunt.hint` |
| `/ah leaderboard [collection]` | View leaderboard | `advancedhunt.leaderboard` |

---

## 🛠️ Admin Commands

| Command | Description | Permission |
|---|---|---|
| `/ah place [collection]` | Enter place mode to add/remove treasures | `advancedhunt.admin.place` |
| `/ah list [collection]` | List all placed treasures in the current world | `advancedhunt.list` |
| `/ah show [radius] [seconds]` | Show glowing armor stands at treasure locations | `advancedhunt.admin.show` |
| `/ah reload` | Reload the plugin configuration | `advancedhunt.admin.reload` |
| `/ah reset <player\|all> <collection\|all>` | Reset treasure progress | `advancedhunt.admin.reset` |
| `/ah bypass [state]` | Toggle visibility of disabled collections | `advancedhunt.treasure.bypass` |
| `/ah rewards` | Open the rewards menu *(look at a treasure first)* | `advancedhunt.admin.rewards` |
| `/ah placeitems` | Open the place items menu | `advancedhunt.admin.place_items` |
| `/ah collection <create\|rename\|delete\|edit\|info>` | Manage collections | see [Permissions](Permissions) |
| `/ah migrate <mysql\|sqlite\|yaml> <--force\|--purge>` | Migrate data to another storage backend | `advancedhunt.admin` |

---

## 📝 Command Details

### `/ah place [collection]`
Enters **place mode**. While in place mode:
- Right-click a block to mark it as a treasure for the specified collection
- Right-click an already placed treasure to remove it
- Your inventory is saved and restored when you exit place mode
- Exit place mode by running `/ah place` again

### `/ah reset`
```
/ah reset <player|all> <collection|all>
```
Examples:
- `/ah reset all all` — wipe all progress for all players and all collections
- `/ah reset Steve easter` — reset Steve's progress in the `easter` collection
- `/ah reset all christmas` — reset all players in the `christmas` collection

### `/ah show [radius] [seconds]`
Temporarily shows glowing armor stands at treasure locations within `radius` blocks.  
Useful for debugging placement. Default radius and duration defined in config.

### `/ah bypass [state]`
Toggles whether inactive (requirements not met) collections are visible to you as an admin.  
Useful for testing seasonal collections before they go live.

### `/ah collection`
| Subcommand | Description | Permission |
|---|---|---|
| `create <n>` | Create a new collection | `advancedhunt.admin.collection.create` |
| `rename <old> <new>` | Rename an existing collection | `advancedhunt.admin.collection.rename` |
| `delete <n>` | Delete a collection and all its data | `advancedhunt.admin` |
| `edit <n>` | Open the collection editor GUI | `advancedhunt.admin.collection.editor` |
| `info <n>` | View UUID and details of a collection | `advancedhunt.collection.info` |

### `/ah migrate`
Migrates your current data to another storage backend.  
The **target** database is configured in `config.yml` under `migration.target`.

| Flag | Description |
|---|---|
| `--force` | Overwrite existing data in the target |
| `--purge` | Delete all data from the source after migration |
