# UltraCollection

A tiered progression plugin for Spigot 1.21.4 that rewards players for their in-game activity — mining, farming, combat, and building — by unlocking exclusive rewards as they reach milestone thresholds.

## Features

- 4 collection categories: **Combat**, **Mining**, **Farming**, **Building**
- 26 tracked items out of the box, fully configurable
- Milestone system with command-based rewards (`give`, `xp`, or any console command)
- Real-time ACTION_BAR feedback on every tracked action
- Interactive GUI menus with visual progress bars
- Modular stats backend via the `StatsProvider` API — plug in any stats plugin
- Built-in integration with [UltraTrackStats](https://github.com/Maxime66410/UltraTrackStats-plugin) (optional soft dependency)
- Anti-cheat: player-placed block detection, crop maturity check

## Requirements

| Requirement | Version |
|---|---|
| Java | 21+ |
| Spigot / Paper | 1.21.4 |
| UltraTrackStats | 1.0.0+ *(optional)* |

> Without a stats provider, the plugin loads but does not track any progress. See [API.md](API.md) to register a custom provider.

## Documentation

| File | Description |
|---|---|
| [SETUP.md](SETUP.md) | Installation and configuration |
| [COMMANDS.md](COMMANDS.md) | Commands and permissions |
| [API.md](API.md) | StatsProvider API for developers |
| [EVENTS.md](EVENTS.md) | Bukkit events and anti-cheat logic |
| [DATABASE.md](DATABASE.md) | Data persistence and stats flow |

## Author

**FurranyStudio** (Maxime66410)
