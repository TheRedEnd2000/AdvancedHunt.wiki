# 🔃 Reset

> Reset player progress manually or on a scheduled basis.

[🏠 Home](Home) | [📦 Collections](Collections)

---

## 🛠️ Manual Reset Command

```
/ah reset all
/ah reset collection <collection>
/ah reset player <player>
/ah reset player <player> <collection>
```
Permission: `advancedhunt.admin.reset`

### Examples

| Command | Effect |
|---|---|
| `/ah reset all` | Wipe all progress for all players in all collections |
| `/ah reset collection easter` | Reset the `easter` collection for everyone |
| `/ah reset player Steve` | Reset Steve across every collection |
| `/ah reset player Steve easter` | Reset Steve only in the `easter` collection |

---

## ⏰ Scheduled / Auto Reset

Configured per collection in **Collection Settings**:
```
/ah collection edit <collection-name>
```

The current plugin stores scheduled resets as a **Progress Reset Cron** value.  
That means resets are driven by a Quartz cron expression rather than a fixed daily/weekly/date-only dropdown.

You can inspect the next scheduled reset with:
```
/ah collection info <collection-name>
```

---

## 🔄 What Happens After a Reset

- The targeted player progress records are removed for the scope you reset
- Players in that scope see those treasures as unfound again
- Collection info will report the next scheduled reset when one is configured

---

## 💡 Tips

- Use **scheduled resets** for recurring events and seasonal reruns
- Test with `/ah reset player <yourself> <collection>` before doing a full server reset
- Combine with [Requirements](Requirements) for fully automated seasonal events that reset themselves
