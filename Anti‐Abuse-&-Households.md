# Anti-Abuse & Households

AFK Area includes a reward-focused IP limit and persistent household grouping.

These controls affect reward eligibility, not whether a player may enter an AFK area.

## Per-IP reward limit

```yaml
anti-abuse:
  max-rewarding-players-per-ip: 2
```

Valid values:

```text
-1  unlimited
1+  maximum rewarding identities per IP
```

With the default value of `2`, at most two eligible reward identities sharing the same IP can occupy reward slots at the same time.

Additional players may still enter the area, remain in `AFK_AREA` and accumulate session time.

## Which players count

The IP-limit calculation considers online players who:

- Have an active AFK area reward session
- Share the same IP
- Have at least one eligible reward
- Do not have the IP-limit bypass

Household members are grouped into one logical identity.

When an IP has more identities than slots, earlier active identities take precedence.

## Bypass

```text
afkarea.bypass.ip-limit
```

This allows rewards without consuming the normal IP-limit slots.

## Unlimited

```yaml
anti-abuse:
  max-rewarding-players-per-ip: -1
```

## Households

Households are persistent groups of player UUIDs.

They are intended for legitimate players sharing the same connection so they count as one logical identity for the IP reward limit.

## Linking players

```text
/afkarea household link Alice Bob
```

Both players must already be known to the server.

A player cannot simultaneously belong to two different households.

## Adding another member

```text
/afkarea household link Alice Charlie
```

If Alice is already in a household and Charlie is not, Charlie joins Alice's household.

## Unlinking

```text
/afkarea household unlink Alice
```

If fewer than two members remain, the household record is removed.

## Inspecting households

```text
/afkarea household info Alice
/afkarea household list
```

## Persistence

Households are stored by UUID, so membership survives name changes.

## Permissions

```text
afkarea.admin.household
afkarea.bypass.ip-limit
afkarea.bypass.rewards
```

The reward bypass prevents rewards entirely; it is different from the IP-limit bypass.

## Diagnostics

```text
/afkarea status [player]
```

The IP reward-slot field can report:

- current identities / limit
- `unlimited`
- `bypass`
- `unavailable`

## Related pages

- [[Configuration]]
- [[Commands & Permissions]]
- [[Rewards]]
- [[Statistics]]
