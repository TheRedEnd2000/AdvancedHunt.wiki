# 🥚 AdvancedHunt Wiki

> Create engaging treasure hunts with customizable collections, rewards, and requirements!

[🏠 Home](Home) | [⚙️ Configuration](Configuration) | [📜 Commands](Commands) | [🔑 Permissions](Permissions) | [🔄 Placeholders](Placeholders) | [📦 Collections](Collections) | [📋 Menus](Menu-Overview)

---

## 🌟 Overview

**AdvancedHunt** (v4.0.0) lets you create customizable treasure hunts on your Minecraft server.  
Players explore the world, collect hidden treasures, earn rewards, and compete on leaderboards.

---

## 📋 Requirements

| Dependency | Required | Notes |
|---|---|---|
| [NBT-API](https://modrinth.com/plugin/nbtapi) | ✅ Yes | Required for treasure block handling |
| [PacketEvents](https://modrinth.com/plugin/packetevents) | ✅ Yes | Required since v4.0.0 |
| [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) | ❌ Optional | Enables placeholders in scoreboards etc. |

---

## 🚀 Quick Start

1. Drop `NBT-API.jar`, `PacketEvents.jar` and `AdvancedHunt.jar` into your `/plugins` folder
2. Restart the server
3. Create your first collection: `/ah collection create <name>`
4. Enter place mode: `/ah place <name>`
5. Right-click any block to mark it as a treasure
6. Exit place mode and configure rewards: `/ah rewards` (while looking at a treasure)
7. Let players explore and find treasures!

---

## ✨ Features

- 📦 Multiple independent collections
- ⏰ Flexible time-based requirements (seasonal events, date ranges)
- 🎁 Customizable reward commands with rarity system
- 📊 Per-player progress tracking
- 🏆 Built-in leaderboards per collection
- 💡 Hint system with interactive minigames (Reaction, Memory/Simon Says)
- ✨ Configurable particle effects per treasure state
- 🔊 Fully configurable sounds for every action
- 🎆 Fireworks on treasure find
- 🌍 Multi-language support (EN, DE, FR, VN, BN, ZH)
- 💾 MySQL, SQLite, YAML storage
- 🔌 PlaceholderAPI integration
- 🎨 Hex color support in messages
- 👁️ Client-side hiding when collection is disabled

---

## 🔧 Version Compatibility

| Minecraft Version | Support |
|---|---|
| 1.14.4 – 1.21.x | ✅ Full support |
| 1.13 – 1.14.3 | ⚠️ Partial (water protection unavailable) |
| 1.9.4 – 1.12.2 | ℹ️ Legacy, limited functionality |

---

## 🌍 Supported Languages

| Code | Language |
|---|---|
| `en` | English (default) |
| `de` | German |
| `fr` | French |
| `vn` | Vietnamese |
| `bn` | Bangla |
| `zh` | Simplified Chinese |

---

## 📚 Documentation

### Core
- [⚙️ Configuration](Configuration) — Full config.yml reference
- [📜 Commands](Commands) — All player & admin commands
- [🔑 Permissions](Permissions) — All permission nodes
- [🔄 Placeholders](Placeholders) — PlaceholderAPI integration

### Collections & Features
- [📦 Collections](Collections) — Create and manage collections
- [⏰ Requirements](requirements) — Time-based conditions
- [🎁 Rewards](rewards) — Reward command system
- [🔃 Reset](reset) — Manual & scheduled resets

### Menus
- [📋 Menu Overview](Menu-Overview) — All GUI menus
- [📊 Progress](progress) — Progress tracking menu
- [💡 Hints](hint) — Hint system & minigames
- [🏆 Leaderboard](leaderboard) — Leaderboard menu
- [📝 Item List](list) — Placed treasure list

---

## 🆘 Support

- 💬 Join the [Discord](https://discord.gg/7x2fzYKucZ) for help & bug reports
- 🐛 **Do NOT report bugs as reviews on SpigotMC**
- 📖 Check this wiki first before asking
