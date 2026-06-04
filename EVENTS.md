# Events

UltraCollection registers four Bukkit event listeners. This page describes what each one tracks and the validation rules applied before crediting progress.

---

## BlockBreakEvent — Mining & Farming

**Listener:** `CollectionBreakListener`
**Categories:** `MINING`, `FARMING`

Fired when a player breaks a block. Progress is credited only if all of the following conditions are met:

1. The block's location is **not** in the placed-blocks registry (see [DATABASE.md](DATABASE.md)). If it is, the block was previously placed by a player and is removed from the registry — no credit.
2. The broken block's `Material` name matches a key in `Items.yml` with category `MINING` or `FARMING`.
3. **Farming only:** if the block implements `Ageable` (wheat, pumpkin stem, etc.), its age must equal its maximum age — only fully grown crops are counted.

---

## EntityDeathEvent — Combat

**Listener:** `CollectionMobListener`
**Category:** `COMBAT`

Fired when an entity dies. Progress is credited only if:

1. The entity has a killer (`getKiller() != null`) — natural deaths and deaths from other mobs are ignored.
2. The entity's type name (e.g. `ZOMBIE`, `SKELETON`) matches a key in `Items.yml` with category `COMBAT`.

---

## BlockPlaceEvent — Building

**Listener:** `CollectionPlaceListener`
**Category:** `BUILDING`

Fired when a player places a block. Two things happen:

1. If the placed block's type matches any item in `Items.yml` and the block is **not** `Ageable`, the block's location is added to the placed-blocks registry to prevent it from being credited again as a MINING/FARMING break.
2. If the item's category is `BUILDING`, progress is credited to the player.

---

## InventoryClickEvent — Menus

**Listener:** `MenuListener`

Handles navigation inside UltraCollection's GUI inventories:

- Clicks in any UltraCollection inventory are cancelled (no item pickup).
- Clicking the **« Back** arrow (slot 53) in an items menu reopens the category menu.
- Clicking a category icon in the categories menu opens the corresponding items menu.
