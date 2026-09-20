# Configuration

AFK Area stores its main settings in:

```text
plugins/AFKArea/config.yml
```

The file is created automatically when the plugin starts for the first time.

Player-facing messages and display text are stored separately in:

```text
plugins/AFKArea/messages.yml
```

## Default configuration

```yaml
afk:
  mark-after-seconds: 300
  teleport-after-seconds: 1800
  auto-teleport:
    enabled: true
    target-area: spawn-afk

visibility:
  hide-from-players: true
  hide-from-tablist: true
  staff-view-permission: afkarea.staff.see-hidden

anti-abuse:
  max-rewarding-players-per-ip: 2

database:
  backend: json
  use-queue: true
  timeout-millis: 5000
  pool-size: 5
  table-prefix: afkarea_
  mysql:
    url: ""
    user: ""
    password: ""

display:
  bossbar:
    enabled: true
    color: yellow
    style: progress
  actionbar:
    enabled: true
```

## AFK settings

### `afk.mark-after-seconds`

```yaml
afk:
  mark-after-seconds: 300
```

Controls how many seconds a player must remain inactive before being marked AFK automatically.

The default value is:

```text
300 seconds = 5 minutes
```

The value must be `0` or greater.

For details about how player activity is detected, see [[04 - AFK Handling]].

### `afk.teleport-after-seconds`

```yaml
afk:
  teleport-after-seconds: 1800
```

Controls the total idle time required before a player may be automatically moved into the configured AFK area.

The default value is:

```text
1800 seconds = 30 minutes
```

This is the **total idle duration**, not an additional delay after the player is marked AFK.

With the default settings:

```text
5 minutes  -> player becomes AFK
30 minutes -> player is moved to the AFK area
```

The teleport value must be greater than `0` and must not be lower than `afk.mark-after-seconds`.

### `afk.auto-teleport.enabled`

```yaml
afk:
  auto-teleport:
    enabled: true
```

Enables or disables automatic teleporting after the configured idle duration.

When disabled, players may still become AFK and can still enter AFK areas manually.

### `afk.auto-teleport.target-area`

```yaml
afk:
  auto-teleport:
    target-area: spawn-afk
```

The technical ID of the AFK area used for automatic teleporting and the `/afkarea` command.

The configured area must exist and have a valid teleport destination.

If automatic teleporting is enabled, this value may not be empty.

See [[03 - AFK Areas]] for creating and configuring areas.

## Visibility

### `visibility.hide-from-players`

```yaml
visibility:
  hide-from-players: true
```

Controls whether players inside an AFK area are hidden from regular players in the game world.

### `visibility.hide-from-tablist`

```yaml
visibility:
  hide-from-tablist: true
```

Controls whether players inside an AFK area are hidden from regular players in the player list.

Staff visibility is handled separately through the configured bypass permission.

### `visibility.staff-view-permission`

```yaml
visibility:
  staff-view-permission: afkarea.staff.see-hidden
```

Players with this permission can continue to see players hidden by AFK Area.

The default permission is:

```text
afkarea.staff.see-hidden
```

The permission may be changed to another permission node if required.

If the value is left blank, AFK Area cannot provide the staff visibility bypass.

See [[06 - Commands & Permissions]] for the complete permission reference.

## Anti-abuse

### `anti-abuse.max-rewarding-players-per-ip`

```yaml
anti-abuse:
  max-rewarding-players-per-ip: 2
```

Controls how many players from the same IP address may receive AFK area rewards at the same time.

Valid values are:

```text
-1     unlimited
1+     maximum number of rewarding players per IP
```

`0` is not valid.

This limit only affects reward eligibility. It does not prevent additional players from entering an AFK area.

Players with the appropriate bypass permission can ignore this limit.

Households can be used to explicitly group players sharing the same connection.

See [[08 - Anti-Abuse & Households]] for details.

## Database

The default backend is JSON:

```yaml
database:
  backend: json
```

Supported backend values are:

```text
json
h2
mysql
```

The `mysql` backend can be used with compatible MySQL or MariaDB servers.

A basic installation does not require an external database.

### MySQL configuration

When using the `mysql` backend, configure:

```yaml
database:
  backend: mysql
  mysql:
    url: "jdbc:mysql://localhost:3306/minecraft"
    user: "minecraft"
    password: "your-password"
```

The URL and user must not be empty when the MySQL backend is selected.

Other database settings include:

```yaml
database:
  use-queue: true
  timeout-millis: 5000
  pool-size: 5
  table-prefix: afkarea_
```

The table prefix may only contain letters, numbers and underscores.

Database configuration is initialized when the plugin starts.

**Changing database settings with `/afkarea reload` does not reconnect the database. A server restart is required for database changes to take effect.**

See [[12 - Database & Storage]] for complete storage configuration.

## Bossbar

```yaml
display:
  bossbar:
    enabled: true
    color: yellow
    style: progress
```

### `display.bossbar.enabled`

Enables or disables the AFK area bossbar globally.

### `display.bossbar.color`

Supported colors are:

```text
pink
blue
red
green
yellow
purple
white
```

### `display.bossbar.style`

Supported styles are:

```text
progress
notched-6
notched-10
notched-12
notched-20
```

The bossbar text itself is configured in `messages.yml`.

See [[10 - Bossbar & Actionbar]] for details.

## Actionbar

```yaml
display:
  actionbar:
    enabled: true
```

Enables or disables the AFK area actionbar globally.

The actionbar text and the fallback text used when no reward is scheduled are configured in `messages.yml`.

See [[10 - Bossbar & Actionbar]] for details.

## Messages

Player-facing messages are stored in:

```text
plugins/AFKArea/messages.yml
```

Messages support both:

- MiniMessage formatting
- Legacy `&` color codes

For example:

```text
<green>You received a reward!</green>
```

or:

```text
&aYou received a reward!
```

AFK state messages, area messages, administrative responses, reward messages, bossbar text and actionbar text can all be customized there.

## Reloading configuration

Most configuration and message changes can be applied without restarting the server:

```text
/afkarea reload
```

Permission:

```text
afkarea.admin.reload
```

A successful reload updates the active configuration, messages, displays and visibility behavior.

Database connection settings are the exception and require a server restart.

## Configuration validation

AFK Area validates `config.yml` during startup and reload.

Invalid values are reported in the server console.

Examples of invalid configuration include:

- Negative AFK timing values
- A teleport timeout lower than the AFK timeout
- An empty target area while automatic teleporting is enabled
- Unsupported database backends
- Invalid database pool or timeout values
- Invalid bossbar colors or styles
- An IP reward limit of `0`

If an invalid configuration is detected during `/afkarea reload`, the reload is rejected and the previously active configuration remains in use.

## Next steps

After reviewing the main configuration:

1. [[03 - AFK Areas]] — Create your first AFK area.
2. [[04 - AFK Handling]] — Learn how AFK detection and automatic teleporting work.
3. [[07 - Rewards]] — Configure rewards for your areas.
4. [[10 - Bossbar & Actionbar]] — Customize AFK area displays.