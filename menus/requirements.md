# Requirements Menu

The modern plugin uses ACT rules instead of the old legacy Hours and Season style requirements.

For the full ACT authoring reference, examples, and cron notes, see [ACT scheduling reference](../Scheduling).

## Access

Open a collection from the [Collection menu](collection), then open its requirements editor.

## What ACT Means

Each rule combines three parts:

```text
[DATE_RANGE] [DURATION] [CRON_EXPRESSION]
```

- `DATE_RANGE` limits when the rule can exist.
- `DURATION` controls how long the collection stays active after a trigger.
- `CRON_EXPRESSION` controls when activation starts.

## Rule Behavior

- A collection can have multiple ACT rules.
- Rules are evaluated with OR semantics.
- If any enabled rule is currently active, the collection is available.

## Editor Flow

The requirements editor exposes menus for:

- Rule list management
- Rule creation
- Date range editing
- Duration editing
- Cron editing
- Preset-assisted ACT setup

## Examples

```text
[*] [2h] [0 0 8 * * ?]
```

Daily hunt, active for two hours starting at 8:00 AM.

```text
[2025-12-20:2025-12-26] [24h] [0 0 0 * * ?]
```

Available all day during the defined holiday date range.

## Important Distinction

ACT rules control collection availability.

They do not reset player progress. Progress resets are configured separately in the [Reset menu](reset).
