dPlayerProfiles exposes a public Java API for other plugins to query profiles, drive achievement progress, and manage badges programmatically.

---

## Maven dependency

Add the jar to your project as a local or system dependency. There is no public Maven repository yet - use the jar from the Releases page:

```xml
<dependency>
    <groupId>com.dogetennant</groupId>
    <artifactId>dPlayerProfiles</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

Declare dPlayerProfiles as a soft-dependency in your `plugin.yml`:

```yaml
softdepend:
  - dPlayerProfiles
```

---

## Getting the API instance

```java
import com.dogetennant.dplayerprofiles.DPlayerProfiles;
import com.dogetennant.dplayerprofiles.DPlayerProfilesAPI;

Plugin raw = Bukkit.getPluginManager().getPlugin("dPlayerProfiles");
if (raw instanceof DPlayerProfiles dpp) {
    DPlayerProfilesAPI api = dpp.getAPI();
    // use api...
}
```

Always null-check before using - the plugin may not be installed.

---

## API reference

### `getProfile(UUID uuid)`

Returns the cached `PlayerProfile` for an **online** player, or `null` if the profile is not loaded (player is offline).

```java
PlayerProfile profile = api.getProfile(player.getUniqueId());
if (profile != null) {
    int completed = profile.completedAchievementCount();
    long playtime = profile.getPlaytimeSeconds();
    int streak    = profile.getLoginStreak();
    boolean done  = profile.isCompleted("zombie_slayer");
    long progress = profile.getProgress("zombie_slayer");
}
```

---

### `incrementProgress(Player player, String achievementId, long amount)`

Adds `amount` to the player's progress toward the specified achievement. If the new total meets or exceeds the threshold, the achievement is completed, rewards are fired, and a notification is sent.

```java
api.incrementProgress(player, "zombie_slayer", 5);
```

- The player must be **online** with a loaded profile.
- Has no effect if the achievement is already completed.

---

### `forceComplete(Player player, String achievementId)`

Immediately completes an achievement regardless of current progress, firing all rewards and notifications.

```java
api.forceComplete(player, "zombie_slayer");
```

- Has no effect if already completed.

---

### `grantBadge(Player player, String badgeId)`

Grants a badge to an online player. Saves to the database immediately.

```java
api.grantBadge(player, "veteran");
```

- Has no effect if the player already holds the badge.
- Automatically triggers a chain-achievement check after granting.

---

### `revokeBadge(Player player, String badgeId)`

Removes a badge from an online player.

```java
api.revokeBadge(player, "veteran");
```

---

### `getAchievements()`

Returns an unmodifiable `Map<String, AchievementConfig>` of all registered achievements, keyed by ID.

```java
Map<String, AchievementConfig> all = api.getAchievements();
```

---

### `getBadges()`

Returns an unmodifiable `Map<String, BadgeConfig>` of all registered badges, keyed by ID.

```java
Map<String, BadgeConfig> all = api.getBadges();
```

---

## PlayerProfile fields

| Method | Return type | Description |
|---|---|---|
| `getUuid()` | `UUID` | Player UUID |
| `getUsername()` | `String` | Last known username |
| `getPlaytimeSeconds()` | `long` | Total playtime in seconds |
| `getLoginStreak()` | `int` | Current consecutive daily login streak |
| `getLoginCount()` | `int` | Total login count |
| `completedAchievementCount()` | `int` | Number of completed achievements |
| `isCompleted(String id)` | `boolean` | Whether a specific achievement is completed |
| `getProgress(String id)` | `long` | Current progress toward an achievement |
| `getBadges()` | `List<Map.Entry<String,Long>>` | Badge IDs and grant timestamps |
| `hasBadge(String id)` | `boolean` | Whether the player holds a badge |
| `getPinnedBadges()` | `List<String>` | Currently pinned badge IDs (max 3) |
| `isPrivate()` | `boolean` | Whether the profile is set to private |

---

## Example: reward players from your own plugin

```java
@EventHandler
public void onMyCustomEvent(MyCustomEvent event) {
    Player player = event.getPlayer();

    Plugin raw = Bukkit.getPluginManager().getPlugin("dPlayerProfiles");
    if (!(raw instanceof DPlayerProfiles dpp)) return;

    DPlayerProfilesAPI api = dpp.getAPI();
    api.incrementProgress(player, "my_custom_achievement", 1);
}
```