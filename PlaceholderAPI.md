dPlayerProfiles registers a PlaceholderAPI expansion with the identifier `dpp` when PlaceholderAPI is installed. No extra setup is needed - the expansion is registered automatically on plugin enable.

---

## Available placeholders

| Placeholder | Returns |
|---|---|
| `%dpp_achievements_completed%` | Number of achievements the player has completed |
| `%dpp_achievements_total%` | Total number of achievements defined on the server |
| `%dpp_badges_count%` | Number of badges the player holds |
| `%dpp_login_streak%` | Current consecutive daily login streak |
| `%dpp_playtime_hours%` | Total playtime in whole hours |
| `%dpp_playtime_formatted%` | Playtime formatted as `Xd Xh Xm` |

---

## Example usage

**Scoreboard (CMI / FeatherBoard / etc.):**
```
Achievements: %dpp_achievements_completed% / %dpp_achievements_total%
Badges: %dpp_badges_count%
Playtime: %dpp_playtime_formatted%
Login Streak: %dpp_login_streak% days
```

**Tab list header:**
```
&6Achievements: &f%dpp_achievements_completed%&7/&f%dpp_achievements_total%
```

---

## Notes

- Placeholders return data from the **in-memory profile cache**. If a player is offline their profile is not cached and placeholders return `0` or an empty string.
- The expansion uses the identifier `dpp` - all placeholders begin with `%dpp_`.
- The expansion version matches the dPlayerProfiles plugin version.