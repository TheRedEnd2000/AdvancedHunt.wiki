# ACT Scheduling Reference

ACT means Availability, Cycle, and Timing. It controls when a collection is available.

A collection can have multiple ACT rules, and the collection becomes available when any enabled rule is active.

## Format

```text
[DATE_RANGE] [DURATION] [CRON_EXPRESSION]
```

All three parts are required and each part must be wrapped in brackets.

## 1. Date Range

Valid forms:

- `*`
- `YYYY-MM-DD:YYYY-MM-DD`

Examples:

```text
[*]
[2025-12-01:2025-12-31]
[2025-06-15:2025-06-15]
```

Notes:

- Start and end dates are inclusive.
- Dates are evaluated in the server timezone.
- If the current date is outside the range, the rule is inactive.

## 2. Duration

Valid forms:

- `*`
- `<number><unit>`

Units:

- `s` seconds
- `m` minutes
- `h` hours
- `d` days

Examples:

```text
[*]
[30m]
[2h]
[7d]
```

## 3. Cron Expression

Valid forms:

- `NONE`
- A Quartz cron expression with 6 or 7 fields

Quartz field order:

```text
second minute hour day-of-month month day-of-week [year]
```

Useful symbols:

- `*` every value
- `?` no specific value for day-of-month or day-of-week
- `-` range
- `,` list
- `/` increment
- `L` last
- `W` weekday-nearest
- `#` nth day-of-week

Examples:

```text
[NONE]
[0 0 9 * * ?]
[0 0 12 ? * MON-FRI]
[0 */30 * * * ?]
[0 0 14 ? * SAT,SUN]
```

## Complete Examples

### Always available

```text
[*] [*] [NONE]
```

### Daily morning event

```text
[*] [2h] [0 0 8 * * ?]
```

### Weekend event

```text
[*] [4h] [0 0 14 ? * SAT,SUN]
```

### Christmas week

```text
[2025-12-20:2025-12-26] [24h] [0 0 0 * * ?]
```

## Multiple Rules

Rules use OR semantics.

Example:

```text
Rule 1: [*] [48h] [0 0 0 ? * SAT]
Rule 2: [2025-12-25:2025-12-25] [24h] [0 0 0 25 12 ?]
```

That collection is available on weekends and on Christmas Day.

## Common Mistakes

### Missing brackets

```text
* 8h 0 0 9 * * ?
```

Correct:

```text
[*] [8h] [0 0 9 * * ?]
```

### Wrong date format

```text
[12/25/2025:12/25/2025] [8h] [NONE]
```

Correct:

```text
[2025-12-25:2025-12-25] [8h] [NONE]
```

### Wrong cron shape

```text
[*] [8h] [9 * * * *]
```

Correct:

```text
[*] [8h] [0 0 9 * * ?]
```

## Best Practices

- Use descriptive rule names in the editor.
- Test cron expressions before deploying them.
- Remember that overlapping rules keep the collection available for the combined window.
- Keep ACT availability and [Reset menu](menus/reset) progress-reset behavior aligned.

## Related Pages

- [Requirements menu](menus/requirements)
- [Reset menu](menus/reset)
- [Collection menu](menus/collection)
