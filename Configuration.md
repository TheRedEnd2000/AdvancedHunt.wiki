# ⚙️ Configuration

> Complete reference for `config.yml`

[🏠 Home](Home) | [📜 Commands](Commands) | [🔑 Permissions](Permissions)

---

## 📄 Full config.yml

```yaml
config-version: 4.0

storage:
  # Options: SQLITE, MYSQL, YAML
  type: SQLITE

  # MySQL Configuration (only needed if type is MYSQL)
  mysql:
    host: localhost
    port: 3306
    database: advancedhunt
    username: root
    password: password

# Supported languages: en, de, bn, vi
language: en

command:
  # First value = primary command, all others = aliases. Requires server restart to change.
  name: advancedhunt|ah|ahunt|treasure|treasures
  # Native Minecraft command suggestions via Brigadier. Disable if you have command issues.
  brigadier-integration: false

rewards:
  # Regex patterns — commands matching these are blocked from being added or executed.
  command-blacklist:
    - "^([^:]+:)?execute\\b"
    - "^([^:]+:)?op\\b"
    - "^([^:]+:)?deop\\b"
    - "^([^:]+:)?kill\\b"
    - "^([^:]+:)?summon\\b"
    - "^([^:]+:)?setblock\\b"
    - "^([^:]+:)?fill\\b"
    - "^([^:]+:)?reload\\b"
    - "^([^:]+:)?rl\\b"
    - "^([^:]+:)?stop\\b"
    - "^([^:]+:)?restart\\b"
    - "^([^:]+:)?kick\\b"
    - "^([^:]+:)?whitelist\\b"
    - "^([^:]+:)?ban\\b"
    - "^([^:]+:)?ban-ip\\b"
    - "^([^:]+:)?pardon\\b"
    - "^([^:]+:)?pardon-ip\\b"
    - "^([^:]+:)?pex\\b"
    - "^([^:]+:)?lp\\b"
    - "^([^:]+:)?luckperms\\b"
    - "^([^:]+:)?perm\\b"
    - "^([^:]+:)?perms\\b"
    - "^([^:]+:)?permission\\b"
    - "^([^:]+:)?permissions\\b"
  # true = also block blacklisted commands at runtime (not just in GUI)
  block-execution: true

particle-settings:
  enabled: true
  view-distance: 32
  # Shown for treasures the player hasn't found yet
  not-found:
    enabled: true
    particle: CRIT
    count: 3
    speed: 0.01
    offset:
      x: 0.3
      y: 0.3
      z: 0.3
  # Shown for treasures the player already found
  found-by-player:
    enabled: true
    particle: HAPPY_VILLAGER
    count: 2
    speed: 0.03
    offset:
      x: 0.3
      y: 0.2
      z: 0.3
  # Shown in single-player-find mode when another player already collected it
  found-by-others:
    enabled: false   # disabled by default for performance
    particle: WAX_OFF
    count: 2
    speed: 0.3
    offset:
      x: 0.3
      y: 0.2
      z: 0.3

# Shows an action bar message when a player is near a treasure
proximity-settings:
  enabled: true
  range: 10

leaderboard:
  display-limit: 100          # Max entries shown in GUI per collection
  cache-refresh-interval: 300 # Seconds between cache refreshes (default: 5 min)

hint:
  enabled: true
  cooldown-seconds: 300       # Seconds between hints per player
  proximity-range: 50         # Max search radius in blocks
  apply-cooldown-on-fail: true
  apply-cooldown-to-operators: false
  reveal-coordinate: RANDOM   # Options: X, Z, RANDOM

  minigames:
    enabled: true
    type: RANDOM              # Options: REACTION, MEMORY, RANDOM

    reaction:
      enabled: true
      required-clicks: 15     # Clicks needed to win
      update-time: 20         # Ticks before target moves (20 = 1 second)

    memory:
      enabled: true
      rounds: 5               # Rounds to complete
      display-time: 20        # Ticks each color is shown

updater:
  enabled: true
  dependencies:
    PacketEvents: false
    NBT-API: false
    PlaceholderAPI: false

sounds:
  enabled: true
  treasure-found:
    enabled: true
    sound: ENTITY_PLAYER_LEVELUP
    volume: 1.0
    pitch: 1.5
  collection-completed:
    enabled: true
    sound: UI_TOAST_CHALLENGE_COMPLETE
    volume: 1.0
    pitch: 1.0
  treasure-placed:
    enabled: true
    sound: BLOCK_NOTE_BLOCK_PLING
    volume: 1.0
    pitch: 2.0
  treasure-broken:
    enabled: true
    sound: BLOCK_NOTE_BLOCK_SNARE
    volume: 0.6
    pitch: 0.8
  treasure-already-found:
    enabled: true
    sound: BLOCK_NOTE_BLOCK_BASS
    volume: 0.7
    pitch: 0.5
  treasure-claimed-by-other:
    enabled: true
    sound: ENTITY_ENDERMAN_TELEPORT
    volume: 0.6
    pitch: 0.8
  block-protected:
    enabled: true
    sound: ENTITY_VILLAGER_NO
    volume: 0.8
    pitch: 1.0
  place-mode-break-denied:
    enabled: true
    sound: ITEM_SHIELD_BLOCK
    volume: 0.4
    pitch: 0.9
  place-mode-collect-denied:
    enabled: true
    sound: BLOCK_NOTE_BLOCK_BASS
    volume: 1.0
    pitch: 1.0
  collection_unavailable:
    enabled: true
    sound: BLOCK_BEACON_DEACTIVATE
    volume: 1.0
    pitch: 1.0

fireworks:
  enabled: true
  silent: false
  power:
    min: 1
    max: 2
  effects:
    flicker: true
    trail: true
    # Available: BALL, BALL_LARGE, STAR, BURST, CREEPER
    types:
      - BALL
      - BALL_LARGE
      - STAR
      - BURST
      - CREEPER
  colors:
    # Available: AQUA, BLACK, BLUE, FUCHSIA, GRAY, GREEN, LIME, MAROON,
    # NAVY, OLIVE, ORANGE, PURPLE, RED, SILVER, TEAL, WHITE, YELLOW
    list:
      - AQUA
      - BLUE
      - PURPLE
      - RED
      - ORANGE
      - YELLOW
      - LIME
      - WHITE
  fade-colors:
    enabled: true
    list:
      - WHITE
      - SILVER
      - GRAY

# Used ONLY when running '/ah migrate mysql' — defines the TARGET database
migration:
  target:
    host: "localhost"
    port: 3306
    database: "advancedhunt_target"
    username: "root"
    password: "password"
```

---

## 🔍 Section Reference

### Storage
| Key | Options | Default |
|---|---|---|
| `storage.type` | `SQLITE`, `MYSQL`, `YAML` | `SQLITE` |
| `storage.mysql.*` | host, port, db, user, pass | — |

See [Storage and Migration](Storage-Migration) for backend selection, YAML file layout, and `/ah migrate` behavior.

### Language
| Key | Options |
|---|---|
| `language` | `en`, `de`, `bn`, `vi` |

### Command
| Key | Description |
|---|---|
| `command.name` | Primary command + aliases, separated by `\|`. First = primary. Needs restart. |
| `command.brigadier-integration` | Native Minecraft command tab-complete. Disable if issues occur. |

### Migration
| Key | Description |
|---|---|
| `migration.target.*` | Temporary target connection used only by `/ah migrate mysql` |

See [Storage and Migration](Storage-Migration) for migration flags, safety checks, and backend switching behavior.

### Particles
Each of `not-found`, `found-by-player`, `found-by-others` supports:  
`enabled`, `particle` (Bukkit particle name), `count`, `speed`, `offset.x/y/z`

| State | Default Particle | Meaning |
|---|---|---|
| `not-found` | `CRIT` | Player hasn't found this treasure yet |
| `found-by-player` | `HAPPY_VILLAGER` | Player already found this treasure |
| `found-by-others` | `WAX_OFF` | Another player claimed it (single-player-find mode) |

### Sounds
Each sound entry supports: `enabled`, `sound` (Bukkit sound name), `volume`, `pitch`

| Event | Default Sound |
|---|---|
| `treasure-found` | `ENTITY_PLAYER_LEVELUP` |
| `collection-completed` | `UI_TOAST_CHALLENGE_COMPLETE` |
| `treasure-placed` | `BLOCK_NOTE_BLOCK_PLING` |
| `treasure-broken` | `BLOCK_NOTE_BLOCK_SNARE` |
| `treasure-already-found` | `BLOCK_NOTE_BLOCK_BASS` |
| `treasure-claimed-by-other` | `ENTITY_ENDERMAN_TELEPORT` |
| `block-protected` | `ENTITY_VILLAGER_NO` |
| `place-mode-break-denied` | `ITEM_SHIELD_BLOCK` |
| `place-mode-collect-denied` | `BLOCK_NOTE_BLOCK_BASS` |
| `collection_unavailable` | `BLOCK_BEACON_DEACTIVATE` |

### Fireworks
| Key | Description |
|---|---|
| `fireworks.enabled` | Fire firework when player finds a treasure |
| `fireworks.silent` | Suppress launch/explosion sound |
| `fireworks.power.min/max` | Random flight power range (1–3) |
| `fireworks.effects.types` | List of firework shapes to randomly pick from |
| `fireworks.colors.list` | List of main colors to randomly pick from |
| `fireworks.fade-colors` | Colors the firework fades to after explosion |

---

## 💡 Tips
- Use **LuckPerms** to fine-tune which players can do what
- Keep `block-execution: true` in production for security
- Lower `cache-refresh-interval` if you want leaderboards to update faster (uses more CPU)
- Set `brigadier-integration: false` if players see duplicate command suggestions
