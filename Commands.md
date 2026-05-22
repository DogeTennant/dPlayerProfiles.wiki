## Root command

| Command | Aliases | Description |
|---|---|---|
| `/dplayerprofiles <subcommand>` | `/dp`, `/dpp` | Main command - runs any subcommand below |

---

## Player commands

These are usable by all players with the `dplayerprofiles.use` permission (default: everyone).

### `/profile [player]`
**Aliases:** `/me`

Opens the profile GUI for yourself or another player.

```
/profile              → your own profile
/profile Steve        → Steve's profile (requires dplayerprofiles.profile.others)
```

### `/achievements [player]`

Opens the achievements GUI for yourself or another player.

```
/achievements
/achievements Steve
```

---

## `/dp` subcommands

### `/dp help`
Lists all available subcommands.

### `/dp me`
Opens your own profile GUI. Equivalent to `/profile`.

### `/dp profile <player>`
Opens another player's profile GUI.

### `/dp achievements [player]`
Opens the achievements GUI.

### `/dp leaderboard`
Opens the server leaderboard GUI (ranked by achievements completed, then badge count).

### `/dp rewards <achievement>`
Opens the in-game reward editor for the specified achievement ID.  
**Permission:** `dplayerprofiles.admin`

### `/dp language <code>`
Switches the server language to the specified locale code (e.g. `en_us`, `cs_cz`).  
**Permission:** `dplayerprofiles.admin`

### `/dp reload`
Reloads config, language files, achievement definitions, badge definitions, and GUI layouts.  
**Permission:** `dplayerprofiles.admin`

### `/dp reset <player>`
Wipes **all** data for a player (achievements, badges, playtime, streak, points).  
**Permission:** `dplayerprofiles.admin`

### `/dp resetach <player> <achievementId>`
Resets a single achievement for a player (progress and completion both cleared).  
**Permission:** `dplayerprofiles.admin`

### `/dp complete <player> <achievementId>`
Force-completes an achievement for a player, firing rewards and notifications.  
**Permission:** `dplayerprofiles.admin`

### `/dp badge give <player> <badgeId>`
Grants a badge to a player.  
**Permission:** `dplayerprofiles.admin`

### `/dp badge remove <player> <badgeId>`
Revokes a badge from a player.  
**Permission:** `dplayerprofiles.admin`

### `/dp private <on|off>`
Toggles your own profile privacy. Private profiles can only be seen by players with `dplayerprofiles.profile.bypass-private`.  
**Permission:** `dplayerprofiles.use`

---

## Tab-completion

All subcommands support tab-completion. Player names and achievement/badge IDs are suggested automatically.