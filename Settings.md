# 🔧 Settings

> General plugin settings — sounds, fireworks, particles, and place items.

[🏠 Home](Home) | [⚙️ Configuration](Configuration)

---

## 🔊 Sounds

All sounds are configured in `config.yml` under `sounds`.  
Each sound event has: `enabled`, `sound` (Bukkit sound name), `volume`, `pitch`.

```yaml
sounds:
  enabled: true   # Master toggle for all sounds
  treasure-found:
    sound: ENTITY_PLAYER_LEVELUP
    volume: 1.0
    pitch: 1.5
  collection-completed:
    sound: UI_TOAST_CHALLENGE_COMPLETE
  treasure-placed:
    sound: BLOCK_NOTE_BLOCK_PLING
  treasure-broken:
    sound: BLOCK_NOTE_BLOCK_SNARE
  treasure-already-found:
    sound: BLOCK_NOTE_BLOCK_BASS
  treasure-claimed-by-other:
    sound: ENTITY_ENDERMAN_TELEPORT
  block-protected:
    sound: ENTITY_VILLAGER_NO
  place-mode-break-denied:
    sound: ITEM_SHIELD_BLOCK
  place-mode-collect-denied:
    sound: BLOCK_NOTE_BLOCK_BASS
  collection_unavailable:
    sound: BLOCK_BEACON_DEACTIVATE
```

---

## 🎆 Fireworks

Fired when a player finds a treasure.

```yaml
fireworks:
  enabled: true
  silent: false           # true = no launch/explosion sound
  power:
    min: 1                # Minimum flight power
    max: 2                # Maximum flight power
  effects:
    flicker: true
    trail: true
    types: [BALL, BALL_LARGE, STAR, BURST, CREEPER]  # Picks random
  colors:
    list: [AQUA, BLUE, PURPLE, RED, ORANGE, YELLOW, LIME, WHITE]
  fade-colors:
    enabled: true
    list: [WHITE, SILVER, GRAY]
```

---

## ✨ Particles

Shown around treasures. Configured under `particle-settings`.

| State | Default Particle | Meaning |
|---|---|---|
| `not-found` | `CRIT` | Player hasn't collected this yet |
| `found-by-player` | `HAPPY_VILLAGER` | Player already collected this |
| `found-by-others` | `WAX_OFF` | Claimed by another player (single-player-find mode) |

```yaml
particle-settings:
  enabled: true
  view-distance: 32       # Blocks
  not-found:
    particle: CRIT
    count: 3
    speed: 0.01
    offset:
      x: 0.3
      y: 0.3
      z: 0.3
```

---

## 🧱 Place Items

Custom treasure block types are managed via:
```
/ah placeitems
```
Permission: `advancedhunt.admin.place_items`

- Save any block or item as a treasure type preset
- Includes support for **custom player heads**
- Great for themed hunts (Easter eggs, Christmas presents, Halloween items)
- A **PlayerHead Icon Editor** tool is available in the plugin repository under `Tools/PlayerHeadIcon_Editor`

---

## 🔄 Auto-Updater

```yaml
updater:
  enabled: true           # Check for new AdvancedHunt versions
  dependencies:
    PacketEvents: false   # Auto-download PacketEvents updates
    NBT-API: false
    PlaceholderAPI: false
```

Set dependency values to `true` if you want AdvancedHunt to automatically download updates for those dependencies.  
When a required dependency is missing and auto-download is enabled, the plugin will attempt to download it and asks for a restart afterwards.
