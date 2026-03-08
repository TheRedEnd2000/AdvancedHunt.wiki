# Hint Menu

Use `/advancedhunt hint` to start the hint workflow.

## How Hints Work

The hint system searches for a nearby unfound treasure and, if the player succeeds, reveals a coordinate hint.

The exact coordinate behavior is configured with `hint.reveal-coordinate`:

- `X`
- `Z`
- `RANDOM`

## Available Minigame Modes

### Reaction

The player must click the moving target quickly enough to reach the required click count.

Relevant config:

- `hint.minigames.reaction.required-clicks`
- `hint.minigames.reaction.update-time`

### Memory

The player repeats a growing sequence.

Relevant config:

- `hint.minigames.memory.rounds`
- `hint.minigames.memory.display-time`

### Random

The plugin can choose between enabled minigame types automatically.

## Cooldown Behavior

The hint system supports:

- A normal cooldown after use
- Optional cooldown on failure
- Optional cooldown exemption or inclusion for operators

## Related Config

- `hint.enabled`
- `hint.cooldown-seconds`
- `hint.proximity-range`
- `hint.apply-cooldown-on-fail`
- `hint.apply-cooldown-to-operators`
- `hint.minigames.enabled`
- `hint.minigames.type`
