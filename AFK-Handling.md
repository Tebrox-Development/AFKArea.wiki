# AFK Handling

AFK Area uses three runtime states:

```text
ACTIVE
AFK
AFK_AREA
```

## Automatic AFK detection

With the default configuration:

```text
5 minutes idle  -> AFK
30 minutes idle -> automatic AFK area teleport
```

`teleport-after-seconds` is the total idle duration.

## Tracked activity

AFK Area records activity from:

- Movement/input
- Looking around
- Chat
- Commands
- Inventory clicks and drags
- Block/item interaction
- Entity interaction
- Held-item changes
- Swapping hands
- Dropping items
- Leaving spectator mode
- Respawning
- Leaving a bed

Normal activity changes an `AFK` player back to `ACTIVE`.

## Manual AFK

```text
/afk
```

This toggles between `ACTIVE` and `AFK`.

Manual AFK does not shorten the automatic teleport timeout; automatic teleporting still uses total tracked idle time.

## Automatic teleporting

When enabled, an AFK player reaching the configured timeout is teleported to the configured target area.

The target must exist, be enabled and have a valid teleport destination.

## Automation suspension

Automatic AFK handling is suspended for players who:

- Have `afkarea.bypass.auto-afk`
- Are in spectator mode
- Are dead
- Are sleeping

Their activity timer is refreshed while automation is suspended.

## Entering an AFK area

Entering an active AFK area immediately changes the player to:

```text
AFK_AREA
```

This can happen by automatic teleport, manual teleport, walking into the region or joining while inside it.

A session/reward timer starts on entry.

## Activity inside an AFK area

Activity inside an AFK area does not change the player back to `ACTIVE`.

## Leaving an AFK area

Leaving the area:

- Ends the session
- Ends reward progress
- Returns the player to `ACTIVE`
- Refreshes the activity timer
- Restores visibility
- Persists the completed session for statistics

There is no automatic return to the player's previous location.

## Quitting

Logging out while inside an AFK area ends and persists the session.

Rewards do not continue while the player is offline.

## Diagnostics

```text
/afkarea status [player]
```

Shows state, area, entry source, idle time, session time, next reward and IP reward-slot status.

## Related pages

- [[Configuration]]
- [[AFK Areas]]
- [[Rewards]]
- [[Statistics]]
