# 🎯 AdvancedHunt Configuration Guide (v4.0.0)

> Complete reference for configuring AdvancedHunt treasure hunt plugin

---

## ⚙️ Main Configuration (config.yml)

### 🌍 Basic Settings
```yaml
messages-lang: en  # Available: en, de, bn, vi
storage:
  # Options: SQLITE, MYSQL, YAML
  type: SQLITE

  # MySQL Configuration (Only needed if type is MYSQL)
  mysql:
    host: localhost
    port: 3306
    database: advancedhunt
    username: root
    password: password
```

### 💡 Hint System
```yaml
hint:
  # Enable/disable the hint feature
  enabled: true
  # Cooldown in seconds before player can request another hint
  cooldown-seconds: 300
  # Maximum distance in blocks to search for treasures
  proximity-range: 50
  # Apply cooldown if the player fails the minigame?
  apply-cooldown-on-fail: true
  # Apply cooldown to operators
  apply-cooldown-to-operators: false
  # Which coordinate to reveal: X, Z, or RANDOM (only X or Z)
  reveal-coordinate: RANDOM
  
  # Minigame settings for hints
  minigames:
    # Global setting to enable/disable minigames entirely
    enabled: true
    # Which minigame to use for hints (REACTION, MEMORY, or RANDOM)
    type: RANDOM
    
    # Settings for the Reaction minigame
    reaction:
      enabled: true
      # Number of correct clicks required to win
      required-clicks: 15
      # Time in ticks (20 ticks = 1 second) before the target moves and counts as a miss
      update-time: 20
    
    # Settings for the Memory (Simon) minigame
    memory:
      enabled: true
      # Number of rounds to complete to win
      rounds: 5
      # Time in ticks to show each color during the sequence display
      display-time: 20
```

### 🚫 Command Blacklist
```yaml
rewards:
  # Commands matching these regex patterns will be blocked from being added or executed.
  # Use ^ to match the start and $ to match the end of the command.
  # Matches are case-insensitive.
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
  # If true, blacklisted commands will also be blocked from executing.
  # If false, they will only be blocked when an admin tries to add them via the GUI.
  block-execution: true
```

---

## 💎 Tips & Best Practices

- ⚡ Set reasonable hint cooldowns to balance difficulty
- 🎁 Mix reward types for variety (items, economy, commands)
- 🔄 Use reset options for seasonal or recurring events
- 🚫 Keep blacklist updated for server security

---

## 🔗 Additional Resources

- [Plugin Commands](https://github.com/TheRedEnd2000/AdvancedHunt/wiki/Commands)
- [Permission Nodes](https://github.com/TheRedEnd2000/AdvancedHunt/wiki/Permissions)
- [Placeholders](https://github.com/TheRedEnd2000/AdvancedHunt/wiki/Placeholders)