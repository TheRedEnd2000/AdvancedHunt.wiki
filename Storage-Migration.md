# 💾 Storage and Migration

> Choose a storage backend and safely migrate AdvancedHunt data between YAML, SQLite, and MySQL.

[🏠 Home](Home) | [⚙️ Configuration](Configuration) | [📜 Commands](Commands)

---

## 📌 Supported Storage Types

AdvancedHunt supports three storage backends:

| Type | Use Case |
|---|---|
| `YAML` | Small servers, simple manual inspection, file-based storage |
| `SQLITE` | Default option, single-file database, no external server needed |
| `MYSQL` | Shared hosting, larger servers, external database setup |

The active backend is configured in `config.yml`:
```yaml
storage:
  type: SQLITE
```

---

## ⚙️ Storage Configuration

### YAML

YAML does not need connection settings.

### SQLite

SQLite also does not need host credentials. It uses a local database managed by the plugin.

### MySQL

MySQL uses the `storage.mysql.*` section:
```yaml
storage:
  type: MYSQL
  mysql:
    host: localhost
    port: 3306
    database: advancedhunt
    username: root
    password: password
```

---

## 🗂️ YAML File Layout

When using the YAML backend, the plugin stores data in multiple files and folders under the plugin data folder.

Common files and folders include:

| Path | Purpose |
|---|---|
| `collections/` | Collection data |
| `playerdata/` | Per-player progress |
| `leaderboard.yml` | Cached leaderboard data |
| `finder-index.yml` | Finder lookup index |
| `system.yml` | Internal system data |
| `reward-presets/treasure/` | Treasure reward presets |
| `reward-presets/collection/` | Collection completion presets |
| `place-items/` | Stored place item presets |
| `place-preset-groups.yml` | Persisted place-item groups, including empty groups |

Place items are stored per group under `place-items/<group>/<id>.yml`.

---

## 🔄 Migration Command

Use this command to copy data into another backend:
```text
/ah migrate <mysql|sqlite|yaml> [--force] [--purge]
```

Permission: `advancedhunt.admin.migrate`

Examples:
```text
/ah migrate sqlite
/ah migrate yaml --force
/ah migrate mysql --purge
```

---

## 🎯 How Migration Works

The migration process copies:

- Collections
- Treasures
- Player progress
- Treasure reward presets
- Collection reward presets

When migration succeeds, the plugin:

1. Writes the new `storage.type`
2. Copies `migration.target.*` into `storage.mysql.*` when the target is MySQL
3. Reloads the plugin so the new backend becomes active

---

## 🛑 Existing Data Safety Checks

Before migration starts, the plugin checks whether the **target** backend already contains data.

If it does, migration aborts unless you explicitly choose one of these flags:

| Flag | Effect |
|---|---|
| `--purge` | Deletes data from the target backend before copying |
| `--force` | Continues anyway without cleaning the target first |

`--purge` is the safer option when you want a clean replacement.  
`--force` is available, but the plugin itself warns that it is **not recommended**.

---

## 🐬 MySQL Migration Target

When migrating **to MySQL**, the plugin reads the target connection from `migration.target`:
```yaml
migration:
  target:
    host: localhost
    port: 3306
    database: advancedhunt_target
    username: root
    password: password
```

These values are used only for the migration target connection. After a successful MySQL migration, they are copied into `storage.mysql.*` and the plugin reloads onto the new backend.

If all target values are still left at the default placeholders, the plugin refuses to start a MySQL migration.

---

## 📈 Progress Feedback

Migration shows progress while it runs.

- Players receive ActionBar progress updates
- Console senders receive chat progress messages
- The migration works in stages such as loading, reward presets, collections, treasures, and players

Large datasets may spend some time at `0%` while the plugin scans source and target data.

---

## 💡 Tips

- Keep a backup before changing storage types
- Prefer `SQLITE` or `MYSQL` for larger servers instead of `YAML`
- Use `--purge` when intentionally replacing an old target database
- Double-check `migration.target` before running `/ah migrate mysql`
- After migration, verify collections, rewards, and player progress before deleting old data
