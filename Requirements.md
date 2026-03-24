# ⏰ Requirements

> Availability rules that control when a collection is active and visible.

[🏠 Home](Home) | [📦 Collections](Collections)

---

## 📌 What are Requirements?

AdvancedHunt uses **ACT rules** to define when a collection is available.  
Each rule combines three parts:

| Component | What it controls |
|---|---|
| **Date Range** | The calendar window in which a rule may apply |
| **Duration** | How long the collection stays active once triggered |
| **Cron Schedule** | When the rule starts (Quartz cron format) |

If a collection is unavailable, its treasures can be hidden client-side until the next activation.

---

## ⚙️ Configuring Requirements

Requirements are configured per collection from the collection settings GUI:
```
/ah collection edit <collection-name>
```

From there, open the **ACT Rules** section to add, edit, or remove availability rules.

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

---

## 🔍 Admin Bypass

Admins with the permission `advancedhunt.treasure.bypass` can test inactive collections with:
```
/ah bypass on
/ah bypass off
```

Use `on` while testing ACT rules, then switch it back `off` to match normal player visibility.

---

## 💡 Tips

- Combine a **date range** with a **cron schedule** for recurring seasonal events
- Use `/ah collection info <collection>` to check the next activation time when a collection is currently unavailable
- Test availability rules with `/ah bypass on` before an event goes live
- Keep rule names descriptive so they are easier to maintain in the ACT editor
