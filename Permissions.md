# 🛡️ Permissions

Permissions control who can access certain commands and features in **AdvancedHunt**.  
They allow server owners to customize access for players, admins, and developers.

> 🧭 You can also find command-related permissions on the [Commands](https://github.com/TheRedEnd2000/AdvancedHunt/wiki/Commands) page.

---

## 👥 Player Permissions

| 🧩 Command | 🧷 Permission | 📘 Description |
|------------|---------------|----------------|
| `/treasurehunt collection` | `AdvancedHunt.command.collection` | Switch and edit treasure collections |
| `/treasurehunt help` | `AdvancedHunt.command.help` | Display help and command overview |
| `/treasurehunt progress` | `AdvancedHunt.command.progress` | View your treasure hunting progress |
| `/treasurehunt hint` | `AdvancedHunt.command.hint` | Open the hint menu for clues |
| `/treasurehunt leaderboard` | `AdvancedHunt.command.leaderboard` | View leaderboards of all collections |

---

## 🛠️ Admin Permissions

| ⚙️ Command | 🔐 Permission | 🧾 Description |
|-------------|----------------|----------------|
| `/treasurehunt place` | `AdvancedHunt.command.place` | Enter place mode to add/remove treasures |
| `/treasurehunt list` | `AdvancedHunt.command.list` | List all placed treasures |
| `/treasurehunt show` | `AdvancedHunt.command.show` | Show glowing treasure armor stands |
| `/treasurehunt reload` | `AdvancedHunt.command.reload` | Reload plugin configuration |
| `/treasurehunt settings` | `AdvancedHunt.command.settings` | Open settings configuration GUI |
| `/treasurehunt reset [player\|all] [collection\|all]` | `AdvancedHunt.command.reset` | Reset found treasures |
| `/treasurehunt import` | `AdvancedHunt.command.import` | Import custom player head textures |

---

## 🧩 Permission Groups

### 🛡️ Admin Group  
**Permission:** `AdvancedHunt.group.admin`
- Includes all admin permissions  
- Includes default group permissions  
- **Default:** op  

### 👤 Default Group  
**Permission:** `AdvancedHunt.group.default`
- Basic player permissions  
- **Default:** true  

---

## 📜 Permission Summary

| 🌟 Feature | 🔑 Required Permission | ⚙️ Default |
|-------------|------------------------|-------------|
| Basic Finding | `AdvancedHunt.FindTreasures` | ✅ true |
| Break Treasures | `AdvancedHunt.BreakTreasure` | 🔒 op |
| Place Treasures | `AdvancedHunt.PlaceTreasure` | 🔒 op |
| Bypass Cooldowns | `AdvancedHunt.IgnoreCooldown` | 🔒 op |
| Switch Collections | `AdvancedHunt.ChangeCollections` | ✅ true |
| Create Collections | `AdvancedHunt.CreateCollection` | 🔒 op |
| Configure Rewards | `AdvancedHunt.OpenRewards` | 🔒 op |

---

## 💡 Tips
- Use a permission manager like **LuckPerms** for full control.    
