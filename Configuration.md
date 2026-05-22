All settings live in `plugins/dPlayerProfiles/config.yml`. Use `/dp reload` to apply changes without restarting.

---

## Full annotated config.yml

```yaml
storage:
  type: sqlite          # "sqlite" or "mysql"
  table-prefix: ""      # Prepended to all table names. E.g. "dpp_" → "dpp_players"
  mysql:
    host: localhost
    port: 3306
    database: dplayerprofiles
    username: root
    password: ''
    pool-size: 10             # HikariCP connection pool size
    connection-timeout: 30000 # ms before a connection attempt times out
    max-lifetime: 1800000     # ms before a connection is retired (30 min)

language: en_us   # Language file to load from translations/<code>.yml

# Track and reward consecutive daily logins.
streaks-enabled: true

# How many players to show in the /dp leaderboard GUI.
leaderboard-size: 10

# How often (in seconds) to flush accumulated playtime to the database.
# Lower = safer on crash, higher = fewer writes. Default: 60.
playtime-update-interval: 60

anti-afk:
  enabled: true
  timeout: 300   # Seconds of no camera movement before a player is considered AFK.
                 # Chatting always resets the timer regardless.

coreprotect:
  enabled: true
  lookup-time: 0  # Hours of history to check. 0 = all time.
                  # Requires CoreProtect installed.

# How to notify players when they complete an achievement.
# Options: title | chat | both
achievement-notification: both

# Lock entire achievement categories behind a permission node.
# Players without the permission cannot see or progress achievements in that category.
# category-permissions:
#   pvp: dplayerprofiles.category.pvp
#   secret: dplayerprofiles.category.secret
category-permissions: {}

points:
  enabled: true
  points-per-node: 100    # Points required to advance one node on the path
  node-count: 50          # Total number of nodes in the progression path
  milestone-interval: 10  # Every Nth node is a milestone (0 = no milestones)
```

---

## Option reference

### storage.type
`sqlite` (default) or `mysql`. SQLite stores data in `plugins/dPlayerProfiles/data.db`. MySQL requires filling in the `mysql` block.

### language
The locale code of the active language file. Bundled options: `en_us`, `cs_cz`. You can add your own file to `plugins/dPlayerProfiles/translations/<code>.yml`.

### streaks-enabled
When `true`, the plugin tracks consecutive daily login streaks and fires `LOGIN_STREAK` achievement triggers.

### leaderboard-size
Maximum number of players shown in the leaderboard GUI. Ranked by achievements completed, ties broken by badge count.

### playtime-update-interval
How often (seconds) in-memory playtime is flushed to the database. Lower values protect against data loss on crash but increase database writes.

### anti-afk
Prevents `TIME_PLAYED` achievements from progressing while a player is AFK. AFK is detected when the player's camera (yaw/pitch) has not changed for `timeout` seconds. Sending a chat message always resets the AFK timer.

### coreprotect
When enabled, the plugin queries CoreProtect before crediting a block-break or block-place event to prevent players from farming achievements by repeatedly breaking and replacing the same block.  
Requires CoreProtect with API v9+.

### achievement-notification
Controls how players are told they completed an achievement:
- `title` - sends a title/subtitle to the screen
- `chat` - sends a chat message
- `both` - sends both

Server-wide broadcast is configured per-achievement (`broadcast: true` in the achievement file).

### category-permissions
Maps category names to permission nodes. See [Permissions](Permissions).

### points
See [Points System](Points-System) for details.