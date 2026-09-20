# WorldGuard Integration

AFK Area can use existing WorldGuard regions instead of native cuboids.

WorldGuard support is optional.

## Requirements

Install:

- WorldEdit
- WorldGuard

AFK Area detects WorldGuard automatically during startup.

If WorldGuard is not available, native cuboid areas continue to work normally.

## Creating a WorldGuard-backed area

Stand in the world containing the WorldGuard region and run:

```text
/afkarea create spawn-afk worldguard spawn_region
```

Syntax:

```text
/afkarea create <area-id> worldguard <region-id>
```

AFK Area verifies that the WorldGuard region exists in the current world before saving the area.

## Setting the teleport destination

The WorldGuard region defines area membership only.

Set the arrival location separately:

```text
/afkarea setteleport spawn-afk
```

The teleport location may be inside or outside the WorldGuard region and may be in another world.

## Changing the linked region

```text
/afkarea setregion spawn-afk another_region
```

The replacement region is resolved in the world where the command is executed.

## Including child regions

A WorldGuard-backed AFK area can optionally include child and descendant regions of its configured root region.

Enable child-region handling with:

```text
/afkarea includechildren <area> yes
```

Disable it again with:

```text
/afkarea includechildren <area> no
```

When enabled, players inside WorldGuard child or descendant regions are treated as being inside the same AFK area.

The configured WorldGuard region acts as the root region. Child relationships themselves are managed through WorldGuard.

You can verify the current setting with:

```text
/afkarea info <area>
```

The region information shows whether child regions are included.

## Region lookup

AFK Area stores both the world name and WorldGuard region ID.

If the configured world is unavailable or the WorldGuard region no longer exists, that area cannot be used as an active runtime area.

A warning is written to the server console when AFK Area cannot build the WorldGuard region provider.

## Overlapping areas

WorldGuard-backed areas use the same AFK Area priority system as native cuboids:

```text
/afkarea setpriority spawn-afk 10
```

WorldGuard's own region priority is not used to choose between AFK Area definitions.

## WorldGuard is optional

If WorldGuard is removed:

- AFK Area still starts
- Native cuboid areas continue to work
- WorldGuard-backed AFK areas are skipped at runtime
- Warnings are logged for affected areas

## Troubleshooting

If a region is reported as missing:

1. Confirm WorldGuard is enabled.
2. Confirm WorldEdit is installed.
3. Confirm the region ID.
4. Confirm you are in the correct world.
5. Confirm the region still exists.

See [[Troubleshooting]].

## Related pages

- [[Installation]]
- [[AFK Areas]]
- [[Commands & Permissions]]
