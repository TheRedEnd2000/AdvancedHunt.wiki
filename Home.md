# AdvancedHunt Wiki

[Home](./Home) | [Configuration](Configuration) | [Commands](Commands) | [Placeholders](Placeholders) | [Place mode](Placing) | [Place items](PlaceItems) | [Scheduling](Scheduling) | [Migration](Migration) | [Menus](menus/index)

This wiki documents the current AdvancedHunt plugin line. If you are running the archived 3.x plugin, use the wiki in the legacy workspace folder instead.

## What AdvancedHunt Does

AdvancedHunt lets you build collection-based treasure hunts with reusable place-item presets, configurable rewards, per-collection leaderboards, player progress tracking, and time-based availability rules.

Core systems:

- Collections with independent settings and rewards
- ACT scheduling for timed availability
- Optional per-collection progress reset schedules
- Reward presets and per-treasure overrides
- Hint minigames with cooldown control
- PlaceholderAPI support
- YAML, SQLite, and MySQL storage

## Quick Start

1. Install the plugin and restart the server.
2. Confirm the main command and aliases in `config.yml` under `command.name`.
3. Run `/advancedhunt collection` to open the collection editor.
4. Create a collection.
5. Run `/advancedhunt place <collection>` to enter place mode.
6. Place treasures, then configure rewards, ACT rules, and reset behavior from the collection settings.
7. Let players use `/advancedhunt progress <collection>`, `/advancedhunt leaderboard <collection>`, and `/advancedhunt hint`.

## Command Aliases

The shipped default aliases are:

```text
/advancedhunt
/ah
/ahunt
/treasure
/treasures
```

These aliases come from `config.yml` and can be changed.

## Version Support

| Minecraft version | Support | Notes |
| --- | --- | --- |
| 1.14.4 to 1.21.x | Full | Primary supported range |
| 1.13 to 1.14.3 | Partial | Water protection is unavailable |
| 1.9.4 to 1.12.2 | Legacy | Reduced functionality |

## Important Concepts

### Collections

Collections are the top-level unit in AdvancedHunt. Each collection has its own treasures, rewards, availability rules, leaderboard, and progress reset settings.

### ACT Rules

Availability is controlled with ACT rules: date range, duration, and cron trigger. A collection is available when any enabled ACT rule is active.

### Rewards

Rewards can be configured at collection level and at treasure level. Reward presets can be reused, set as defaults for newly placed treasures, or applied in bulk.

### Place Items

Place mode and place-item presets are separate workflows. Place mode is used to place treasures into the world. Place-item presets define the reusable items that admins can place.

## Where To Go Next

- [Configuration](Configuration) for every top-level config section
- [Commands](Commands) for command syntax and permission notes
- [Placeholders](Placeholders) for PlaceholderAPI usage
- [Place mode](Placing) for the operator placement workflow
- [Place item presets](PlaceItems) for grouped placement items
- [Scheduling](Scheduling) for full ACT syntax and examples
- [Migration](Migration) for backend migration behavior
- [Menu overview](menus/index) for the in-game editor flow

## Support Notes

- `/advancedhunt help` shows command help in game.
- PacketEvents is required for `/advancedhunt show` hologram previews.
- PlaceholderAPI placeholders register automatically when PlaceholderAPI is installed.