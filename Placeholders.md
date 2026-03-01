# 🧩 PlaceholderAPI Integration (v4.0.0)

**AdvancedHunt** integrates seamlessly with **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)**  
to provide dynamic, real-time placeholders for scoreboards, menus, and other supported plugins.

> ⚙️ **Setup Tip:**  
> Make sure **PlaceholderAPI** is installed and enabled on your server.  

---

## 📜 Available Placeholders

| 🏷️ Placeholder | 🧾 Description | 💡 Example |
|----------------|----------------|------------|
| `%advancedhunt_found_count%` | Total of total found treasures | `33` |
| `%advancedhunt_collection_size%` | Total number of available collections | `5` |
| `%advancedhunt_max_treasures_<collection>%` | Total treasures in the current collection | `10` |
| `%advancedhunt_found_treasures_<collection>%` | Number of treasures the player has found | `7` |
| `%advancedhunt_has_found_<treasure_id>%` | Boolean if the player has found the treasure by id | `false`|
| `%advancedhunt_remaining_count_<collection>% or %advancedhunt_remaining_treasures_<collection>%` | Number of treasures still to be found | `3` |

---

## 🏆 Leaderboard Placeholders

| 🏷️ Placeholder | 🧾 Description |
|----------------|----------------|
| `%advancedhunt_leaderboard_name_<collection>_<position>% or %advancedhunt_top_player_<collection>_<position>%` | The name of the player at a given leaderboard position |
| `%advancedhunt_leaderboard_score_<collection>_<position>% or %advancedhunt_top_score_<collection>_<position>%` | The number of treasures found by the player in that position |
