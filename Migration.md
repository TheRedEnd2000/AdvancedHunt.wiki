# Storage Migration

Use `/advancedhunt migrate <yaml|sqlite|mysql> [--force] [--purge]` to move AdvancedHunt data into another backend.

## Supported Targets

- `yaml`
- `sqlite`
- `mysql`

## What Migration Does

The plugin creates a target repository, checks whether it already contains data, copies collections, treasures, player data, and reward presets, then switches the live storage backend to the new type.

After a successful migration, the plugin reloads itself against the new backend.

## Existing Data Protection

Before copying anything, the plugin checks the target backend for existing:

- Collections
- Treasures
- Player data
- Treasure reward presets
- Collection reward presets

If target data already exists and neither `--force` nor `--purge` is supplied, migration aborts instead of merging blindly.

## Flags

### `--force`

Allows migration to continue even when the target already contains data.

Use this only when you intentionally want to migrate into a non-empty target.

### `--purge`

Deletes existing target data before migration begins.

This is the safer choice when you want a clean destination backend.

## MySQL Target Handling

MySQL migration does not use the live `storage.mysql` block as the destination.

Instead, it reads the temporary target connection from:

```yaml
migration:
  target:
    host: localhost
    port: 3306
    database: advancedhunt_target
    username: root
    password: password
```

If all target values are still at the shipped defaults, the plugin treats MySQL migration as not configured and refuses to continue.

After a successful migration to MySQL, the plugin applies the new storage backend and resets the migration-only target section.

## Recommended Procedure

1. Back up the current data.
2. Configure the target backend.
3. Run migration without flags first if you want the safety check.
4. Use `--purge` when replacing existing target data.
5. Use `--force` only when you understand the target already contains data and still want to proceed.
