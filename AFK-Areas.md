# AFK Areas

AFK areas define the locations in which players enter the dedicated `AFK_AREA` state.

Each area can have its own region, teleport destination, priority and reward configuration.

Supported region types:

- Native cuboid
- WorldGuard

## Area IDs and names

Every area has a stable technical ID, for example:

```text
spawn-afk
```

IDs may contain lowercase letters, numbers, `-` and `_`. The first character must be a lowercase letter or number.

New areas initially use their technical ID as their display name.

Rename the display name without changing the ID:

```text
/afkarea rename spawn-afk Spawn AFK Area
```

## Creating a native cuboid

Set both corners:

```text
/afkarea pos1
/afkarea pos2
```

Both positions must be in the same world.

Create the area:

```text
/afkarea create spawn-afk cuboid
```

The corner order does not matter.

## Creating a WorldGuard area

```text
/afkarea create spawn-afk worldguard spawn_region
```

The WorldGuard region must exist in the world where the command is executed.

See [[WorldGuard Integration]].

## Teleport destination

Stand at the desired arrival location and run:

```text
/afkarea setteleport spawn-afk
```

AFK Area stores world, coordinates, yaw and pitch.

The teleport destination may be outside the region and may be in another world.

Test it with:

```text
/afkarea tp spawn-afk
```

## Default area

Configured in `config.yml`:

```yaml
afk:
  auto-teleport:
    target-area: spawn-afk
```

The same target is used by `/afkarea`.

## Redefining a cuboid

```text
/afkarea pos1
/afkarea pos2
/afkarea redefine spawn-afk
```

This changes only the cuboid region.

## Changing a WorldGuard region

```text
/afkarea setregion spawn-afk another_region
```

## Area priorities

Set priority:

```text
/afkarea setpriority spawn-afk 10
```

Higher numbers are checked first.

If equal-priority areas overlap, the technical area ID is used as a deterministic tie-breaker.

## Listing and inspecting

```text
/afkarea list
/afkarea info spawn-afk
```

`info` shows name, enabled state, priority, region and teleport destination.

## Deleting an area

```text
/afkarea delete spawn-afk
```

If the deleted ID is still configured as the automatic target, automatic teleporting and `/afkarea` will no longer have a valid destination.

## Enabled state

New areas are enabled by default.

Disabled areas are excluded from runtime region detection and automatic teleporting.

The enabled state is persisted, but there is currently no dedicated administration command for changing it.

## Live updates

Successful area changes rebuild active regions and resynchronize online players. A restart is not required.

## Related pages

- [[Configuration]]
- [[AFK Handling]]
- [[WorldGuard Integration]]
- [[Commands & Permissions]]
- [[Rewards]]
