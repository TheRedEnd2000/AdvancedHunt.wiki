# 🔑 Permissions

> All permission nodes for AdvancedHunt.

[🏠 Home](Home) | [📜 Commands](Commands)

---

## 👤 Player Permissions

These are granted to all players by default (`default: true`).

| Permission | Description |
|---|---|
| `advancedhunt.help` | Use `/ah help` |
| `advancedhunt.leaderboard` | View leaderboards |
| `advancedhunt.progress` | View own progress |
| `advancedhunt.hint` | Use the hint menu |

---

## 🛠️ Admin Permissions

These default to **op only**.

| Permission | Description |
|---|---|
| `advancedhunt.admin` | Admin bundle declared in `plugin.yml` |
| `advancedhunt.admin.reload` | Reload the plugin config |
| `advancedhunt.admin.place` | Enter place mode |
| `advancedhunt.admin.place_items` | Use the place items menu |
| `advancedhunt.admin.show` | Show glowing treasure armor stands |
| `advancedhunt.admin.reset` | Reset player progress |
| `advancedhunt.admin.collection.editor` | Open `/ah collection` |
| `advancedhunt.admin.collection.create` | Create new collections |
| `advancedhunt.admin.collection.rename` | Rename collections |
| `advancedhunt.admin.collection.edit` | Open `/ah collection edit <name>` |
| `advancedhunt.admin.collection.delete` | Use `/ah collection delete <name>` |
| `advancedhunt.admin.rewards` | Configure treasure rewards |
| `advancedhunt.admin.migrate` | Run `/ah migrate ...` |
| `advancedhunt.admin.teleport` | Teleport to treasures from the list menu |
| `advancedhunt.admin.view_finders` | See which players found each treasure |
| `advancedhunt.admin.collection.info` | View collection UUID and info |
| `advancedhunt.admin.list` | Open the treasure list command |
| `advancedhunt.treasure.bypass` | See disabled/inactive collections |

---

## 📋 Permission Summary

| Feature | Permission | Default |
|---|---|---|
| Help command | `advancedhunt.help` | ✅ true |
| View leaderboard | `advancedhunt.leaderboard` | ✅ true |
| View progress | `advancedhunt.progress` | ✅ true |
| Use hints | `advancedhunt.hint` | ✅ true |
| List treasures | `advancedhunt.admin.list` | 🔒 op |
| View collection info | `advancedhunt.admin.collection.info` | 🔒 op |
| Place treasures | `advancedhunt.admin.place` | 🔒 op |
| Place items menu | `advancedhunt.admin.place_items` | 🔒 op |
| Show holograms | `advancedhunt.admin.show` | 🔒 op |
| Reload config | `advancedhunt.admin.reload` | 🔒 op |
| Reset progress | `advancedhunt.admin.reset` | 🔒 op |
| Collection overview | `advancedhunt.admin.collection.editor` | 🔒 op |
| Create collections | `advancedhunt.admin.collection.create` | 🔒 op |
| Rename collections | `advancedhunt.admin.collection.rename` | 🔒 op |
| Edit collections directly | `advancedhunt.admin.collection.edit` | 🔒 op |
| Delete collections | `advancedhunt.admin.collection.delete` | 🔒 op |
| Configure rewards | `advancedhunt.admin.rewards` | 🔒 op |
| Migrate storage | `advancedhunt.admin.migrate` | 🔒 op |
| Teleport to treasure | `advancedhunt.admin.teleport` | 🔒 op |
| View finders | `advancedhunt.admin.view_finders` | 🔒 op |
| Bypass inactive | `advancedhunt.treasure.bypass` | 🔒 op |
| Full admin | `advancedhunt.admin` | 🔒 op |

---

## 💡 Tips

- Use **[LuckPerms](https://luckperms.net/)** for fine-grained permission management
- All nodes are **lowercase**
- `advancedhunt.admin` includes the admin child permissions declared in `plugin.yml`
- For staff who should help players but not manage collections, grant individual nodes rather than `advancedhunt.admin`
