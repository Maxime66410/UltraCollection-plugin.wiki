# Database

UltraCollection does not manage its own player stat database. All stat reads and writes are delegated to a `StatsProvider` implementation. See [API.md](API.md) for details on the interface.

---

## Stats storage

By default, UltraCollection uses **UltraTrackStats** as its stats backend when that plugin is present. UltraTrackStats persists data in a local SQLite database, meaning player progress survives server restarts.

If no provider is registered, stats are not stored anywhere — progress resets on restart.

---

## Placed blocks registry

To prevent players from farming collection progress by repeatedly placing and breaking the same block, UltraCollection maintains a registry of player-placed block locations.

- **File:** `plugins/UltraCollection/placed_blocks.yml`
- **Format:** list of strings in `world:x:y:z` format
- **Loaded** on plugin enable, **saved** on plugin disable

When a player places a tracked block, its location is added to the registry. When that same location is broken, it is removed from the registry and no progress is credited. This persists across server restarts.

---

## Data flow

```
Player action (break / kill / place)
        ↓
Listener validates the event (category, maturity, placed-block check)
        ↓
CollectionManager.handleProgress()  [async thread]
        ↓
StatsProvider.getStat()   → currentScore
StatsProvider.addStat()   → +1
newScore = currentScore + 1
        ↓
newScore matches a milestone threshold?
  → YES : execute reward command (console), send chat message + ACTION_BAR + sound
  → NO  : send ACTION_BAR "+1 ItemName (score)"  [only if collection not fully completed]
```

---

## placed_blocks.yml example

```yaml
locations:
  - world:100:64:-200
  - world:101:64:-200
  - world_nether:0:64:0
```

This file is managed automatically — do not edit it manually.
