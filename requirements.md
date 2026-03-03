# ⏰ Requirements (v4.0.0)

> Time-based conditions that control when a collection is active and visible.

[🏠 Home](Home) | [📦 Collections](Collections)

---

## 📌 What are Requirements?

Requirements let you define **when** a collection is active.  
If the requirements are **not met**, the collection's treasures become invisible to players (client-side).

This is perfect for:
- 🐣 Easter egg hunts (active April 1–20)
- 🎄 Christmas hunts (active December 1–26)
- 🎃 Halloween hunts (active October 25–31)
- Weekend-only events
- Time-of-day restricted hunts

---

## ⚙️ Configuring Requirements

Requirements are set per-collection in the **Collection Editor GUI**:
```
/ah collection edit <collection-name>
```

---

## 📅 Requirement Types

### Date Range
Active between two specific dates. Example: `April 1` → `April 20`

| Field | Description |
|---|---|
| Start date | Day/month when the collection becomes active |
| End date | Day/month when the collection becomes inactive |

### Day of Week
Active only on specific weekdays. Example: Saturday, Sunday only.

### Time of Day
Active only during certain hours. Example: `08:00` → `20:00`

### Annual Recurring
Automatically repeats every year on the same dates. No manual re-setup needed each year.  
Combine with **Date Range** for a full seasonal event setup.

---

## 🔍 Admin Bypass

Admins can always see inactive collections with:
```
/ah bypass
```
Permission: `advancedhunt.treasure.bypass`

Toggle it on to see all treasures regardless of requirements — useful for testing before an event goes live.

---

## 💡 Tips

- Combine **Date Range** + **Annual Recurring** for fully automatic yearly events
- Use **Time of Day** for server-specific peak-hour events
- Test your requirements using `/ah bypass` before launching
- Players with `advancedhunt.treasure.bypass` always see all treasures
