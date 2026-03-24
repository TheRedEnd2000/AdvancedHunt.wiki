# ⏰ Requirements

> Availability rules that control when a collection is active and visible.

[🏠 Home](Home) | [📦 Collections](Collections) | [🔃 Reset](Reset)

---

## 📌 What are Requirements?

AdvancedHunt uses **ACT rules** to define when a collection is available.  
Each rule combines three parts:

| Component | What it controls |
|---|---|
| **Date Range** | The calendar window in which a rule may apply |
| **Duration** | How long the collection stays active once triggered |
| **Cron Schedule** | When the rule starts (Quartz cron format) |

All three parts are stored together in one ACT rule. A collection becomes available when **any enabled rule** is currently active.

If a collection is unavailable, its treasures can be hidden client-side until the next activation.

---

## ⚙️ Configuring Requirements

Requirements are configured per collection from the collection settings GUI:
```
/ah collection edit <collection-name>
```

From there, open the **ACT Rules** section to add, edit, or remove availability rules.

You can also use:
```
/ah collection info <collection>
```
to check whether a collection is currently available and when the next activation is expected.

---

## 🧱 ACT Rule Format

The plugin stores each rule in this structure:
```
[DATE_RANGE] [DURATION] [CRON]
```

Each component is required and wrapped in square brackets.

### 1. Date Range

Controls which calendar dates the rule is allowed to run on.

| Value | Meaning |
|---|---|
| `[*]` | No date restriction |
| `[YYYY-MM-DD:YYYY-MM-DD]` | Inclusive start and end date |

Examples:
```
[*]
[2025-12-01:2025-12-31]
[2025-10-31:2025-10-31]
```

### 2. Duration

Controls how long the collection stays active after the cron trigger fires.

| Value | Meaning |
|---|---|
| `[*]` | Always active once allowed by the date range |
| `[30m]` | Active for 30 minutes |
| `[2h]` | Active for 2 hours |
| `[7d]` | Active for 7 days |

Supported units are `s`, `m`, `h`, and `d`.

### 3. Cron Schedule

Controls when the rule activates.

| Value | Meaning |
|---|---|
| `[NONE]` | Never auto-triggers |
| `[0 0 9 * * ?]` | Quartz cron expression |

The plugin uses **Quartz cron** syntax, not the simpler 5-field Linux crontab format.

Examples:
```
[0 0 9 * * ?]
[0 0 18 ? * MON-FRI]
[0 */30 * * * ?]
[0 0 0 25 12 ?]
```

---

## 🧪 Complete Examples

### Always Available
```
[*] [*] [NONE]
```

### Daily Event For 2 Hours
```
[*] [2h] [0 0 8 * * ?]
```

### Weekend Hunt
```
[*] [4h] [0 0 14 ? * SAT,SUN]
```

### Holiday Event
```
[2025-12-24:2025-12-26] [24h] [0 0 0 * * ?]
```

### Night Event
```
[*] [8h] [0 0 22 * * ?]
```

---

## 🔀 Multiple Rules

Collections can have more than one ACT rule.

- Rules use **OR logic**
- If any enabled rule is active, the collection is available
- Overlapping rules are allowed

Example:
```
Rule 1: [*] [3h] [0 0 8 * * ?]
Rule 2: [*] [3h] [0 0 18 * * ?]
```

This makes the collection available twice per day.

---

## 🧩 Common Rule Patterns

The current ACT preset menu includes ready-made examples such as:

| Preset | Behavior |
|---|---|
| `always_available` | Always active |
| `daily_2h` / `daily_4h` | Activates every day for a fixed duration |
| `weekend_8h` | Weekend-only window |
| `weekly_24h` | Weekly reset-style availability |
| `hourly_30m` | Repeats every hour for 30 minutes |
| `twice_daily_3h` | Activates twice per day |
| `holiday_special` | Seasonal holiday date range |
| `seasonal_summer` | Summer date range |

These presets are good starting points, but you can still edit the date range, duration, and cron parts individually afterwards.

---

## ⚠️ Common Mistakes

- Using a 5-field cron expression instead of Quartz format
- Forgetting square brackets around each ACT component
- Expecting `[NONE]` to make a timed rule repeat automatically
- Creating overlapping rules without realizing the collection will stay available longer
- Forgetting that all dates and trigger times use the server timezone

---

## 🔍 Admin Bypass

Admins with the permission `advancedhunt.treasure.bypass` can test inactive collections with:
```
/ah bypass on
/ah bypass off
```

Use `on` while testing ACT rules, then switch it back `off` to match normal player visibility.

This bypass helps with both disabled collections and collections that are currently inactive because of ACT timing.

---

## 👁️ Visibility Behavior

Requirements only control whether a collection is available. What players actually see depends on the collection settings too.

- If a collection is unavailable, player progress is not deleted automatically
- If **Hide When Not Available** is enabled, treasures can be hidden client-side
- Admins with `advancedhunt.treasure.bypass` can still inspect those treasures while bypass is enabled

For recurring wipes of player progress, use [🔃 Reset](Reset).

---

## 💡 Tips

- Combine a **date range** with a **cron schedule** for recurring seasonal events
- Use `/ah collection info <collection>` to check the next activation time when a collection is currently unavailable
- Test availability rules with `/ah bypass on` before an event goes live
- Keep rule names descriptive so they are easier to maintain in the ACT editor
- Start with one simple rule first, then add extra windows only after the base schedule works

