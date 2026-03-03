# 🔃 Reset (v4.0.0)

> Reset player progress manually or on a scheduled basis.

[🏠 Home](Home) | [📦 Collections](Collections)

---

## 🛠️ Manual Reset Command

```
/ah reset <player|all> <collection|all>
```
Permission: `advancedhunt.admin.reset`

### Examples

| Command | Effect |
|---|---|
| `/ah reset all all` | Wipe all progress for all players in all collections |
| `/ah reset Steve easter` | Reset Steve's progress in the `easter` collection |
| `/ah reset all christmas` | Reset all players' progress in the `christmas` collection |
| `/ah reset Steve all` | Reset Steve's progress in all collections |

---

## ⏰ Scheduled / Auto Reset

Configured per-collection in the **Collection Editor GUI**:
```
/ah collection edit <collection-name>
```

| Schedule Option | Description |
|---|---|
| **Daily** | Resets every day at midnight (server time) |
| **Weekly** | Resets on a specific weekday |
| **On a specific date** | Resets once on a set date |

> ⚠️ The server must be **online** at the scheduled reset time for it to trigger.

---

## 🔄 What Happens After a Reset

- All player found-counts go back to **0**
- Every treasure becomes **collectable again** for all players
- The leaderboard cache refreshes on the next interval
- Reward history is cleared — global rewards can fire again

---

## 💡 Tips

- Use **scheduled resets** for recurring events (e.g. monthly treasure hunt)
- Always test with `/ah reset <yourself> <collection>` before doing a full server reset
- Combine with [Requirements](requirements) for fully automated seasonal events that reset themselves
