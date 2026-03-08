# Configuration Guide

This page documents the shipped `config.yml` for the current AdvancedHunt plugin line.

## Storage

```yaml
storage:
  type: SQLITE
  mysql:
    host: localhost
    port: 3306
    database: advancedhunt
    username: root
    password: password
```

- `type` supports `SQLITE`, `MYSQL`, and `YAML`.
- The `mysql` block is only used when `type: MYSQL`.

## Language And Commands

```yaml
language: en

command:
  name: advancedhunt|ah|ahunt|treasure|treasures
  brigadier-integration: false
```

- `language` selects the built-in language set.
- Supported values: `en`, `de`, `bn`, and `vi`.
- `command.name` defines the main command and aliases with `|` separators.
- `brigadier-integration` enables native command suggestions on supported servers.

## Reward Safety

```yaml
rewards:
  command-blacklist:
    - "^([^:]+:)?execute\\b"
    - "^([^:]+:)?op\\b"
    - "^([^:]+:)?deop\\b"
    - "^([^:]+:)?kill\\b"
  block-execution: true
```

- The shipped config contains a longer default blacklist than the short sample shown above.
- `command-blacklist` uses case-insensitive regular expressions.
- `block-execution: true` blocks blacklisted commands during execution, not only while editing them.

## Particle Settings

```yaml
particle-settings:
  enabled: true
  view-distance: 32
  not-found:
    enabled: true
    particle: CRIT
  found-by-player:
    enabled: true
    particle: HAPPY_VILLAGER
  found-by-others:
    enabled: false
    particle: WAX_OFF
```

- `enabled` toggles the entire particle system.
- `view-distance` controls how far particle rendering is attempted.
- Each particle profile also supports `count`, `speed`, and `offset.x/y/z`.

## Proximity And Leaderboard

```yaml
proximity-settings:
  enabled: true
  range: 10

leaderboard:
  display-limit: 100
  cache-refresh-interval: 300
```

- `proximity-settings` controls the action bar notification when players are near a treasure.
- `leaderboard.display-limit` caps GUI entries per collection.
- `leaderboard.cache-refresh-interval` controls how often leaderboard data is refreshed.

## Hint System

```yaml
hint:
  enabled: true
  cooldown-seconds: 300
  proximity-range: 50
  apply-cooldown-on-fail: true
  apply-cooldown-to-operators: false
  reveal-coordinate: RANDOM
  minigames:
    enabled: true
    type: RANDOM
    reaction:
      enabled: true
      required-clicks: 15
      update-time: 20
    memory:
      enabled: true
      rounds: 5
      display-time: 20
```

- `reveal-coordinate` supports `X`, `Z`, or `RANDOM`.
- `type` supports `REACTION`, `MEMORY`, and `RANDOM`.
- Reaction mode uses `required-clicks` and `update-time`.
- Memory mode uses `rounds` and `display-time`.

## Updater

```yaml
updater:
  enabled: true
  dependencies:
    PacketEvents: false
    NBT-API: false
    PlaceholderAPI: false
```

- `enabled` checks for AdvancedHunt updates.
- Dependency flags control optional dependency update checks.

## Sounds

```yaml
sounds:
  enabled: true
  treasure-found:
    enabled: true
    sound: ENTITY_PLAYER_LEVELUP
    volume: 1.0
    pitch: 1.5
```

The same structure is used for:

- `collection-completed`
- `treasure-placed`
- `treasure-broken`
- `treasure-already-found`
- `treasure-claimed-by-other`
- `block-protected`
- `place-mode-break-denied`
- `place-mode-collect-denied`
- `collection_unavailable`

Each sound block supports `enabled`, `sound`, `volume`, and `pitch`.

## Fireworks

```yaml
fireworks:
  enabled: true
  silent: false
  power:
    min: 1
    max: 2
  effects:
    flicker: true
    trail: true
    types:
      - BALL
      - STAR
  colors:
    list:
      - AQUA
      - BLUE
  fade-colors:
    enabled: true
    list:
      - WHITE
      - SILVER
```

- `power.min` and `power.max` define the random flight strength.
- `effects.types` chooses the allowed random firework shapes.
- `colors.list` and `fade-colors.list` define the color pools.

## Migration Target

```yaml
migration:
  target:
    host: localhost
    port: 3306
    database: advancedhunt_target
    username: root
    password: password
```

These values are used as the destination when migrating into MySQL.

## Related Pages

- [Commands](Commands)
- [Placeholders](Placeholders)
- [Requirements menu](menus/requirements)
- [Reset menu](menus/reset)
