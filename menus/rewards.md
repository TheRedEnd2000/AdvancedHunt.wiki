# Rewards Menu

Reward editing exists in three layers in the modern plugin.

## Collection Rewards

Collection rewards are executed for collection-wide milestones and collection contexts.

## Treasure Rewards

Treasure rewards are attached to a specific placed treasure.

## Reward Presets

Reward presets let you save reusable reward configurations and apply them across collections or treasures.

## Important Preset Behaviors

### Default treasure preset

A collection can define a default treasure reward preset. Newly placed treasures inherit that default.

### Bulk override

The collection editor can also apply a preset over existing treasures in bulk. This is different from setting the default for future placements.

### Preset management command

Use `/advancedhunt rewards` to open reward preset management directly.

## Reward Entry Options

Each reward entry supports:

- A command string
- An enabled or disabled state
- A chance value

The reward blacklist in `config.yml` still applies when editing rewards.

## Practical Workflow

1. Build a reusable preset.
2. Set it as the collection's default treasure preset if future placements should inherit it.
3. Apply a bulk override if already placed treasures must be updated.
4. Open a treasure from the [Treasure list menu](list) for one-off reward changes.
