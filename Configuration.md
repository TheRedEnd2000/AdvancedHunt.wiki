# 🎯 AdvancedHunt Configuration Guide

> Complete reference for configuring AdvancedHunt treasure hunt plugin

---

## ⚙️ Main Configuration (config.yml)

### 🌍 Basic Settings
```yaml
messages-lang: en  # Available: en, de, fr, vn, bn, zh
plugin-name-singular: "treasure"  # Single item name
plugin-name-plural: "treasures"   # Plural item name
prefix: '&f[&eAdvancedHunt&f] &r' # Plugin prefix
```

### 🎮 Core Settings
```yaml
Settings:
  SoundVolume: 3                    # Sound volume (0-15)
  Updater: true                     # Check for updates
  PlayerFoundOneEggRewards: true    # Single treasure rewards
  PlayerFoundAllEggsReward: true    # All treasures rewards
  ShowCoordinatesWhenEggFoundInProgressInventory: false
  ShowFireworkAfterEggFound: true   # 🎆 Celebration effect
  ArmorstandGlow: 10               # ✨ Glow duration in seconds
  ShowEggsNearbyMessageRadius: 10   # 📍 Nearby notification radius
  PluginPrefixEnabled: true        # Show prefix in messages
```

### 💡 Hint System
```yaml
Settings:
  HintCount: 25                    # Required clicks
  HintCooldownSeconds: 1800        # ⏱️ Cooldown between hints (30 min)
  HintUpdateTime: 20               # Update interval in ticks
  HintApplyCooldownOnFail: true    # Apply cooldown on failure
```

### 🏆 Rarity System
```yaml
send-rarity-messages: true
Rarity:
  common:
    display: '&fCOMMON'
    min: 50
    max: 100
  uncommon:
    display: '&aUNCOMMON' 
    min: 10
    max: 50
  rare:
    display: '&9RARE'
    min: 5
    max: 10
  epic:
    display: '&5EPIC'
    min: 1
    max: 5
  legendary:
    display: '&6LEGENDARY'
    min: 0
    max: 1
```

### 🚫 Command Blacklist
```yaml
BlacklistedCommands:
  - op
  - kill
  - summon
  - gamemode
  # Add more commands as needed
```

---

## 📦 Collection Files (eggs/*.yml)

Each collection has its own configuration file defining treasures, requirements, and rewards.

### 🗺️ Structure
```yaml
PlacedEggs:
  '0':
    Rewards:
      '0':
        command: "give %player% diamond 1"
        enabled: true
        chance: 100.0
    World: world
    X: -146
    Y: 71 
    Z: -306
    
Requirements:
  Hours:
    '0': true
    '1': true
    # ... hours 0-23
  Days:
    '1': true  # Monday
    '2': true  # Tuesday
    # ... days 1-7
  Months:
    '1': true  # January
    # ... months 1-12
    
Reset:
  Year: 0    # 0 = no reset
  Month: 0   # 0 = no reset
  Day: 0     # 0 = no reset
  
Enabled: true
MaxEggs: 3
```

### 🎁 Reward Configuration
```yaml
Rewards:
  '0':
    command: "give %player% diamond 1"
    enabled: true
    chance: 100.0  # 100% = always gives reward
  '1':
    command: "eco give %player% 1000"
    enabled: true
    chance: 50.0   # 50% = random chance
```

### 📅 Time Requirements
- **Hours**: 0-23 (24-hour format)
- **Days**: 1-7 (1=Monday, 7=Sunday)
- **Months**: 1-12 (1=January, 12=December)

### 🔄 Reset Options
- **Year**: Number of years before reset (0 = never)
- **Month**: Number of months before reset (0 = never)
- **Day**: Number of days before reset (0 = never)

---

## 👤 Player Data (playerdata/*.yml)

Stores individual player progress and found treasures.

### 📊 Structure
```yaml
FoundEggs:
  collection_name:
    Count: 3
    Name: PlayerName
    '0':
      World: world
      X: -146
      Y: 71
      Z: -306
      Date: 06.10.2024
      Time: '17:32:05'
    '1':
      World: world_nether
      X: 250
      Y: 64
      Z: -180
      Date: 07.10.2024
      Time: '14:15:30'
```

### 📝 Data Fields
- **Count**: Total treasures found in this collection
- **Name**: Player's username
- **World**: World name where treasure was found
- **X, Y, Z**: Coordinates of found treasure
- **Date**: Date found (DD.MM.YYYY)
- **Time**: Time found (HH:MM:SS)

---

## 💎 Tips & Best Practices

- 🎯 Use rarities to create engaging treasure hunts
- ⚡ Set reasonable hint cooldowns to balance difficulty
- 🎁 Mix reward types for variety (items, economy, commands)
- 📍 Consider radius settings for hints in larger worlds
- 🔄 Use reset options for seasonal or recurring events
- 🚫 Keep blacklist updated for server security

---

## 🔗 Additional Resources

- [Plugin Commands](https://github.com/TheRedEnd2000/AdvancedHunt/wiki/Commands)
- [Permission Nodes](https://github.com/TheRedEnd2000/AdvancedHunt/wiki/Permissions)
- [Placeholders](https://github.com/TheRedEnd2000/AdvancedHunt/wiki/Placeholders)