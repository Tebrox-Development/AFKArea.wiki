# AFK Area

AFK Area combines automatic player inactivity handling with dedicated AFK areas for Paper servers.

Players can be marked AFK automatically or manually, moved into configured AFK areas after longer periods of inactivity and rewarded while staying inside them.

AFK areas can use native cuboid regions or optional WorldGuard regions.

## Features

- Automatic and manual AFK handling
- Automatic teleporting after configurable idle time
- Native cuboid AFK areas
- Optional WorldGuard-backed AFK areas
- Cross-world teleport destinations
- Area priorities for overlapping regions
- Player visibility control with staff bypass
- Weighted command rewards
- Interval and milestone reward schedules
- Per-reward permissions and messages
- IP-based reward limiting
- Persistent household grouping
- Persistent AFK session statistics
- Bossbar and actionbar displays
- PlaceholderAPI integration
- TAB integration
- JSON, H2 and MySQL/MariaDB persistence
- MiniMessage and legacy `&` color support

## Requirements

| Requirement | Details |
| --- | --- |
| Paper | 1.21.4 or newer |
| Java | Java 21 or newer; use the version required by your Paper build |
| VertexCore | 1.1.0 or newer |

### Optional integrations

| Integration | Purpose |
| --- | --- |
| WorldGuard + WorldEdit | Use WorldGuard regions as AFK areas |
| PlaceholderAPI | Expose AFK Area placeholders |
| TAB | Use AFK Area data in external player-list formatting |

AFK Area is designed for Paper servers and does not currently support Spigot.

## Getting started

New installations should start here:

1. [[Installation]]
2. [[Configuration]]
3. [[AFK Areas]]
4. [[AFK Handling]]

After creating your first AFK area, you can configure rewards, displays and optional integrations as needed.

## Documentation

### Setup and AFK areas

- [[Installation]] — Install AFK Area and its dependencies
- [[Configuration]] — Main configuration options
- [[AFK Areas]] — Create and manage AFK areas
- [[AFK Handling]] — Automatic AFK detection, manual AFK and teleport behavior
- [[WorldGuard Integration]] — Use WorldGuard regions instead of native cuboids

### Administration

- [[Commands & Permissions]] — Complete command and permission reference
- [[Rewards]] — Reward pools, schedules, weights, commands and messages
- [[Anti-Abuse & Households]] — IP reward limits and household grouping
- [[Bossbar & Actionbar]] — AFK area display configuration
- [[Statistics]] — Persistent player AFK statistics

### Integrations and storage

- [[PlaceholderAPI & TAB]] — Available placeholders and TAB integration
- [[Database & Storage]] — JSON, H2 and MySQL/MariaDB persistence

### Help

- [[Troubleshooting]] — Common problems and diagnostic information

## Basic workflow

A typical AFK Area setup looks like this:

1. Install AFK Area and VertexCore.
2. Configure the automatic AFK timers.
3. Create a native cuboid or WorldGuard AFK area.
4. Set the area's teleport destination.
5. Configure the default automatic teleport area.
6. Add rewards if desired.
7. Configure visibility, displays and optional integrations.

More detailed instructions are available on the individual Wiki pages.

## Project links

- [GitHub repository](https://github.com/Tebrox-Development/AFKArea)
- [Issue tracker](https://github.com/Tebrox-Development/AFKArea/issues)
- [VertexCore](https://github.com/Tebrox-Development/VertexCore)
