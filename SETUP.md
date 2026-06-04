# Setup

## Installation

1. Download `UltraCollection-1.0.0.jar` and drop it into your server's `plugins/` folder.
2. *(Optional)* Install [UltraTrackStats](https://github.com/Maxime66410/UltraTrackStats-plugin) for stat persistence across restarts.
3. Start the server. The plugin generates its config files under `plugins/UltraCollection/Collection/`.

---

## Configuration files

### `Collection/Categories.yml`

Defines the display categories shown in the main menu.

```yaml
categories:
  MINING:                          # Unique identifier — must match item categories in Items.yml
    display_name: "§b⛏ Mining"    # Supports color codes (§) and Unicode
    icon: "DIAMOND_PICKAXE"        # Any valid Bukkit Material name
```

**Available identifiers:** `FARMING`, `MINING`, `COMBAT`, `BUILDING`

Each identifier maps to a specific listener:
- `FARMING` / `MINING` → tracked on block break
- `COMBAT` → tracked on entity kill
- `BUILDING` → tracked on block place

---

### `Collection/Items.yml`

Defines every tracked item and its milestones.

```yaml
items:
  ZOMBIE:                          # Unique key — must match Material name (blocks/ores) or EntityType name (mobs)
    name: "Zombie"                 # Display name shown in menus
    material: "ZOMBIE_HEAD"        # Icon displayed in the items menu
    category: "COMBAT"             # Must match a category key in Categories.yml
    milestones:
      50:                          # Score threshold
        description: "Initiate Hunter"
        command: "give %player% iron_ingot 8"   # %player% is replaced with the player's name
      250:
        description: "Undead Bane"
        command: "give %player% golden_apple 2"
```

**Notes:**
- Milestone commands are executed via the console sender — no permission restrictions apply.
- Thresholds do not need to be sequential or evenly spaced.
- If a `material` value is invalid, the item displays as a `BARRIER` and a warning is logged.
- You can add as many items and milestones as needed without recompiling.

---

## Applying changes

Run `/collection reload` in-game (requires `ultracollection.admin`) to reload both config files without restarting the server.
