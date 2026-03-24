# 🧱 Place Items

> Save reusable treasure block presets, organize them into groups, and hand them out from the place items menu.

[🏠 Home](Home) | [📋 Menu Overview](Menu-Overview) | [⚙️ Settings](Settings)

---

## 📌 What are Place Items?

Place Items are reusable presets for treasure blocks and similar placeable objects.

They let admins:

- Save a block or supported custom item once
- Organize presets into named groups
- Reuse those presets across multiple collections
- Quickly give themselves a copy from the GUI

This is especially useful for themed hunts such as eggs, presents, crates, or custom decorative treasures.

---

## 🎮 Opening the Menu

```text
/ah placeitems
```

Permission: `advancedhunt.admin.place_items`

The command opens the **Place Item Groups** menu.

---

## 🗂️ Groups

The first menu level is a list of groups.

Groups are used to organize presets by theme or event, for example:

- `easter`
- `christmas`
- `halloween`
- `summer_event`

### Group Actions

- **Left-click** a group to open its preset list
- **Right-click** a group to manage it
- Use the create button to add a new group

Groups are case-insensitive for uniqueness checks, so `Easter` and `easter` are treated as the same group.

---

## ➕ Creating a Group

From the group menu, click the create button and enter the group name in chat.

The plugin will reject:

- Empty group names
- Duplicate group names

Empty groups are still persisted, so you can prepare a structure before adding presets.

---

## ✏️ Renaming or Deleting a Group

Right-click a group to open its action menu.

From there you can:

- Rename the group through chat input
- Delete the whole group

Deleting a group also deletes the presets stored inside that group.

---

## 📦 Creating a Preset

Open a group, then use the create button inside that group.

The add menu accepts:

- Normal block items
- ItemsAdder custom block items
- ItemsAdder furniture items

The item is not consumed. The plugin stores a single-item snapshot of it as the preset.

If the item has a display name, that is used as the base preset name. Otherwise the material name is used. If needed, the plugin adds ` 2`, ` 3`, and so on to keep names unique inside the same group.

---

## 🧰 Managing Presets

Inside a group:

- **Left-click** a preset to receive one copy
- **Right-click** a preset to open its action menu

The preset action menu currently supports:

- Giving yourself a copy of the preset item
- Deleting the preset

If your inventory is full, leftover items are dropped naturally at your location.

---

## 🧠 Supported Item Types

Place Items are intended for placeable treasure visuals.

Supported types include:

- Regular Minecraft blocks
- Custom player heads used as decorative treasure blocks
- ItemsAdder custom block items
- ItemsAdder furniture items

If an item cannot be loaded back into a valid block-like item, the GUI falls back to a barrier icon and warns the admin.

---

## 🎨 Custom Heads

Custom player heads work well as treasure presets for things like eggs, presents, or collectibles.

The repository also includes a helper tool under:
```text
Tools/PlayerHeadIcon_Editor
```

Use that tool if you need to prepare custom head textures more comfortably before saving them as presets in-game.

---

## 💾 Storage Notes

Place item data is persisted separately from collections.

- Presets are stored per group
- Group names are persisted even when a group is empty
- Deleting a preset does not affect already placed treasures that were created earlier from that item

For backend and file layout details, see [💾 Storage and Migration](Storage-Migration).

---

## 💡 Tips

- Create one group per event or visual theme
- Use clear preset names so staff can identify them quickly
- Prepare all place items before an event build session starts
- Use custom heads or ItemsAdder assets for more distinctive hunt themes
