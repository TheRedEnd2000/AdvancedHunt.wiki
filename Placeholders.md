# 🧩 PlaceholderAPI Integration

**AdvancedHunt** integrates seamlessly with **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)**  
to provide dynamic, real-time placeholders for scoreboards, menus, and other supported plugins.

> ⚙️ **Setup Tip:**  
> Make sure **PlaceholderAPI** is installed and enabled on your server.  
> You can toggle PlaceholderAPI support in the plugin’s `config.yml`.

---

## 📜 Available Placeholders

| 🏷️ Placeholder | 🧾 Description | 💡 Example |
|----------------|----------------|------------|
| `%advancedhunt_selected_collection%` | The currently selected treasure collection | `Winter 2024` |
| `%advancedhunt_collection_size%` | Total number of available collections | `5` |
| `%advancedhunt_max_treasures%` | Total treasures in the current collection | `10` |
| `%advancedhunt_found_treasures%` | Number of treasures the player has found | `7` |
| `%advancedhunt_remaining_treasures%` | Number of treasures still to be found | `3` |

---

## 🏆 Leaderboard Placeholders

| 🏷️ Placeholder | 🧾 Description |
|----------------|----------------|
| `%advancedhunt_player_name_[position]%` | The name of the player at a given leaderboard position |
| `%advancedhunt_player_count_[position]%` | The number of treasures found by the player in that position |

You can also specify a **specific collection** by appending the collection name to the placeholder:

Add `_[collection]` to get stats for a specific collection:
- `%advancedhunt_player_name_1_winter2024%`
- `%advancedhunt_player_count_1_winter2024%`

## ⚙️ Configuration

Default placeholder values when data is unavailable:
```yaml
PlaceholderAPI:
  collection: 'N/A'  # When collection is null
  name: 'N/A'        # When player name is null  
  count: '-1'        # When count is null
```
