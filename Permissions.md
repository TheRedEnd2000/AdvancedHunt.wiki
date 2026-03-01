# 🛡️ Permissions
Permissions control who can access certain commands and features in **AdvancedHunt**.  
They allow server owners to customize access for players, admins, and developers.
> 🧭 You can also find command-related permissions on the [Commands](https://github.com/TheRedEnd2000/AdvancedHunt/wiki/Commands) page.
---
## 👥 Player Permissions
| 🧩 Command | 🧷 Permission | 📘 Description |
|------------|---------------|----------------|
| `/treasurehunt help` | `advancedhunt.help` | Display help and command overview |
| `/treasurehunt leaderboard` | `advancedhunt.leaderboard` | View leaderboards of all collections |
| `/treasurehunt progress` | `advancedhunt.progress` | View your treasure hunting progress |
| `/treasurehunt hint` | `advancedhunt.hint` | Open the hint menu for clues |

---
## 🛠️ Admin Permissions
| ⚙️ Command | 🔐 Permission | 🧾 Description |
|-------------|----------------|----------------|
| `/treasurehunt reload` | `advancedhunt.admin.reload` | Reload plugin configuration |
| `/treasurehunt show` | `advancedhunt.admin.show` | Show glowing treasure armor stands via hologram |
| `/treasurehunt place` | `advancedhunt.admin.place` | Enter place mode to add/remove treasures |
| `/treasurehunt list` | `advancedhunt.list` | List all placed treasures/collections |
| `/treasurehunt reset` | `advancedhunt.admin.reset` | Reset found treasures for a player or all |
| `/treasurehunt collection edit` (Collection Editor) | `advancedhunt.admin.collection.editor` | Open the collection editor GUI |
| `/treasurehunt placeitems` (Place Items) | `advancedhunt.admin.place_items` | Manage place items |
| — | `advancedhunt.admin.collection.create` | Create new collections |
| — | `advancedhunt.admin.collection.rename` | Rename collections |
| — | `advancedhunt.admin.rewards` | View and edit treasure rewards |
| — | `advancedhunt.admin.teleport` | Teleport to treasures |
| — | `advancedhunt.admin.view_finders` | View who found a treasure |
| — | `advancedhunt.collection.info` | View collection information and UUID |

---
## 🧩 Permission Groups
### 🛡️ Admin Group  
**Permission:** `advancedhunt.admin`
- Includes all admin permissions listed above  
- Includes `advancedhunt.treasure.bypass`  
- **Default:** op  

### 👤 Default Group  
**Permission:** *(no group node — permissions are granted individually)*
- `advancedhunt.help` — **Default:** true  
- `advancedhunt.leaderboard` — **Default:** true  
- `advancedhunt.progress` — **Default:** true  
- `advancedhunt.hint` — **Default:** true  

---
## 📜 Permission Summary
| 🌟 Feature | 🔑 Required Permission | ⚙️ Default |
|-------------|------------------------|-------------|
| Basic Help | `advancedhunt.help` | ✅ true |
| View Leaderboard | `advancedhunt.leaderboard` | ✅ true |
| View Progress | `advancedhunt.progress` | ✅ true |
| Request Hints | `advancedhunt.hint` | ✅ true |
| List Collections | `advancedhunt.list` | 🔒 op |
| View Collection Info | `advancedhunt.collection.info` | 🔒 op |
| Place Treasures | `advancedhunt.admin.place` | 🔒 op |
| Manage Place Items | `advancedhunt.admin.place_items` | 🔒 op |
| Show Holograms | `advancedhunt.admin.show` | 🔒 op |
| Reload Plugin | `advancedhunt.admin.reload` | 🔒 op |
| Reset Player Data | `advancedhunt.admin.reset` | 🔒 op |
| Edit Collections | `advancedhunt.admin.collection.editor` | 🔒 op |
| Rename Collections | `advancedhunt.admin.collection.rename` | 🔒 op |
| Create Collections | `advancedhunt.admin.collection.create` | 🔒 op |
| Configure Rewards | `advancedhunt.admin.rewards` | 🔒 op |
| Teleport to Treasures | `advancedhunt.admin.teleport` | 🔒 op |
| View Finders | `advancedhunt.admin.view_finders` | 🔒 op |
| Bypass Treasure Visibility | `advancedhunt.treasure.bypass` | 🔒 op |
| Full Admin Access | `advancedhunt.admin` | 🔒 op |

---
## 💡 Tips
- Use a permission manager like **LuckPerms** for full control.
- All permission nodes use **lowercase** (e.g. `advancedhunt.admin`, not `AdvancedHunt.command.admin`).