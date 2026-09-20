# Installation

This page covers the installation and first startup of AFK Area.

For configuration options after installation, continue with [[02 - Configuration]].

## Requirements

AFK Area requires:

- **Paper 1.21.4 or newer**
- **VertexCore v1.1.0 or newer**
- A Java version supported by your Paper version

AFK Area itself targets Java 21 bytecode.

The following runtime combinations are tested automatically:

| Paper | Java | Integrations |
| --- | --- | --- |
| Paper 1.21.4 | Java 21 | VertexCore |
| Paper 26.2 | Java 25 | VertexCore |
| Paper 26.2 | Java 25 | VertexCore + WorldGuard |

AFK Area is designed for Paper servers and does not currently support Spigot.

## Required dependency

### VertexCore

[VertexCore](https://github.com/Tebrox-Development/VertexCore) **1.1.0 or newer** is required.

AFK Area uses VertexCore for:

- Command registration
- Configuration handling
- Database and persistence support

AFK Area will not start without VertexCore.

## Optional integrations

The following plugins are optional.

### WorldGuard + WorldEdit

Install WorldGuard and WorldEdit if you want to use existing WorldGuard regions as AFK areas.

Native cuboid AFK areas do not require WorldGuard.

See [[05 - WorldGuard Integration]] for setup details.

### PlaceholderAPI

PlaceholderAPI enables AFK Area placeholders for other plugins.

See [[09 - PlaceholderAPI & TAB]] for the available placeholders.

### TAB

TAB can be used for external player-list formatting.

When TAB is installed together with PlaceholderAPI, AFK Area can expose its player-list suffix through the `%afkarea_tab_suffix%` placeholder.

See [[09 - PlaceholderAPI & TAB]] for details.

## Installing AFK Area

1. Stop the server.
2. Install **VertexCore 1.1.0 or newer** in the server's `plugins` directory.
3. Place the AFK Area JAR in the same `plugins` directory.
4. Install any optional integrations you want to use.
5. Start the server.

A basic installation may look like this:

```text
plugins/
├── AFKArea.jar
└── VertexCore.jar