# Commands

AdvancedHunt reads its root command and aliases from `config.yml` under `command.name`.

Default aliases:

```text
/advancedhunt
/ah
/ahunt
/treasure
/treasures
```

## Player Commands

| Command | Permission | Notes |
| --- | --- | --- |
| `/advancedhunt help [query]` | `advancedhunt.help` | Shows command help and filters by query when provided. |
| `/advancedhunt list` | `advancedhunt.list` | Opens the treasure list only when place mode already has a selected collection; otherwise it prints available collections in chat. |
| `/advancedhunt list <collection>` | `advancedhunt.list` | Opens the treasure list for a specific collection. |
| `/advancedhunt leaderboard <collection>` | `advancedhunt.leaderboard` | Opens the leaderboard for a specific collection. |
| `/advancedhunt progress <collection>` | `advancedhunt.progress` | Opens the player's progress view for a specific collection. |
| `/advancedhunt hint` | `advancedhunt.hint` | Starts the configured hint workflow and minigame. |

## Admin Commands

| Command | Permission | Notes |
| --- | --- | --- |
| `/advancedhunt reload` | `advancedhunt.admin.reload` | Reloads plugin configuration. |
| `/advancedhunt show <radius> <seconds>` | `advancedhunt.admin.show` | Shows nearby treasures temporarily. Requires PacketEvents. |
| `/advancedhunt bypass <on|off>` | `advancedhunt.treasure.bypass` | Toggles treasure visibility bypass for the executing player. |
| `/advancedhunt rewards` | `advancedhunt.admin.rewards` | Opens reward preset management. |
| `/advancedhunt placeitems` | `advancedhunt.admin.place_items` | Opens reusable place-item preset management. |
| `/advancedhunt collection` | `advancedhunt.admin.collection.editor` | Opens the collection editor. |
| `/advancedhunt collection create <name>` | `advancedhunt.admin.collection.create` | Creates a collection. |
| `/advancedhunt collection edit <name>` | `advancedhunt.admin.collection.edit` | Opens settings for a specific collection. |
| `/advancedhunt collection delete <name>` | `advancedhunt.admin.collection.delete` | Deletes a collection. |
| `/advancedhunt collection rename <oldName> <newName>` | `advancedhunt.admin.collection.rename` | Renames a collection. |
| `/advancedhunt collection info <name>` | `advancedhunt.collection.info` | Shows collection information including the UUID. |
| `/advancedhunt place` | `advancedhunt.admin.place` | Turns place mode off if you are already placing. |
| `/advancedhunt place <collection>` | `advancedhunt.admin.place` | Starts place mode for a specific collection. |
| `/advancedhunt reset all` | `advancedhunt.admin.reset` | Resets all player progress. |
| `/advancedhunt reset collection <collection>` | `advancedhunt.admin.reset` | Resets progress for one collection. |
| `/advancedhunt reset player <player>` | `advancedhunt.admin.reset` | Resets all progress for one player. |
| `/advancedhunt reset player <player> <collection>` | `advancedhunt.admin.reset` | Resets one player's progress in one collection. |
| `/advancedhunt migrate <yaml|sqlite|mysql> [--force] [--purge]` | `advancedhunt.admin.migrate` | Migrates storage data to another backend. |

See [Migration](Migration) for the target-data safety checks, purge behavior, and MySQL target configuration.

## Permission Notes

Declared permission defaults in `plugin.yml`:

| Permission | Default |
| --- | --- |
| `advancedhunt.help` | `true` |
| `advancedhunt.list` | `op` |
| `advancedhunt.leaderboard` | `true` |
| `advancedhunt.progress` | `true` |
| `advancedhunt.collection.info` | `op` |
| `advancedhunt.hint` | `true` |
| `advancedhunt.admin` | `op` |
| `advancedhunt.admin.reload` | `op` |
| `advancedhunt.admin.show` | `op` |
| `advancedhunt.admin.collection.editor` | `op` |
| `advancedhunt.admin.collection.rename` | `op` |
| `advancedhunt.admin.collection.create` | `op` |
| `advancedhunt.admin.place` | `op` |
| `advancedhunt.admin.place_items` | `op` |
| `advancedhunt.admin.reset` | `op` |
| `advancedhunt.admin.teleport` | `op` |
| `advancedhunt.admin.view_finders` | `op` |
| `advancedhunt.admin.rewards` | `op` |
| `advancedhunt.treasure.bypass` | `op` |

The command code also checks these nodes:

- `advancedhunt.admin.collection.edit`
- `advancedhunt.admin.collection.delete`
- `advancedhunt.admin.migrate`

At the time of writing, those three permissions are enforced by code but are not declared in `plugin.yml`. If you rely on a permission manager, add them manually.
