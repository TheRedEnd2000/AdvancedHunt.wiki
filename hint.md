# 💡 Hint System (v4.0.0)

> Compass-based treasure hints with interactive minigames.

[🏠 Home](Home) | [⚙️ Configuration](Configuration)

---

## 📌 Overview

The hint system helps players find nearby undiscovered treasures.  
Players must complete a **minigame** to receive a hint.  
A successful hint reveals one coordinate (X or Z) of the nearest unfound treasure.

---

## 🎮 Opening the Hint Menu

```
/ah hint
```
Permission: `advancedhunt.hint` (default: true for all players)

The hint menu shows:
- Whether a hint is available or on cooldown
- Remaining cooldown time
- The minigame to complete

---

## ⚙️ Configuration (`config.yml`)

```yaml
hint:
  enabled: true
  cooldown-seconds: 300         # 5 minutes between hints
  proximity-range: 50           # Max search radius in blocks
  apply-cooldown-on-fail: true  # Apply cooldown even if player fails
  apply-cooldown-to-operators: false
  reveal-coordinate: RANDOM     # Options: X, Z, RANDOM

  minigames:
    enabled: true
    type: RANDOM                # Options: REACTION, MEMORY, RANDOM

    reaction:
      enabled: true
      required-clicks: 15
      update-time: 20           # Ticks before target moves (20 = 1 sec)

    memory:
      enabled: true
      rounds: 5
      display-time: 20          # Ticks each color is shown
```

---

## 🕹️ Minigames

### Reaction Minigame
A target appears in the GUI — click it before it moves!

| Setting | Default | Description |
|---|---|---|
| `required-clicks` | `15` | Number of successful clicks to win |
| `update-time` | `20` | Ticks before target moves (miss = wrong click) |

### Memory Minigame (Simon Says)
Watch a color sequence and repeat it in the correct order.

| Setting | Default | Description |
|---|---|---|
| `rounds` | `5` | Number of rounds to complete |
| `display-time` | `20` | Ticks each color is shown during the sequence |

### Random Mode
Setting `type: RANDOM` randomly picks between Reaction and Memory for each hint request.  
Both minigames must have `enabled: true` for Random to work correctly.

---

## 🧭 Hint Result

After successfully completing the minigame, the player receives:
- One coordinate (X **or** Z) of the nearest unfound treasure within `proximity-range` blocks
- Controlled by `reveal-coordinate`: `X`, `Z`, or `RANDOM`

---

## ⏳ Cooldown

- `cooldown-seconds` — time in seconds before the player can request another hint
- `apply-cooldown-on-fail: true` — cooldown applies even if the player fails the minigame
- `apply-cooldown-to-operators: false` — set to `true` if you want operators to also have cooldowns

---

## 💡 Tips

- Increase `cooldown-seconds` to make hints more rare and valuable
- Decrease `proximity-range` to force players to be closer to treasures before hints work
- Set `apply-cooldown-on-fail: false` if you want players to retry freely after failing
- Use `type: MEMORY` for a harder challenge, `REACTION` for something quicker
