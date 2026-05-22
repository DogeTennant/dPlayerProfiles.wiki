Badges are collectible titles awarded to players. Unlike achievements, badges have no automatic trigger - they are always granted explicitly (via command, as an achievement reward, or through the API).

Each badge is defined in its own `.yml` file inside `plugins/dPlayerProfiles/badges/`.

---

## Badge file format

```yaml
# Unique identifier used in commands, rewards, and achievement prerequisites.
id: veteran

# Display name shown in GUI and chat hover. Supports legacy & color codes.
display-name: "&6Veteran"

# Short description shown in the GUI.
description: "A long-standing member of the community"

# Item material used as the icon in the GUI.
icon: GOLD_NUGGET
```

Save the file and run `/dp reload` to register the badge.

---

## Granting and revoking badges

### Via command
```
/dp badge give <player> <badgeId>
/dp badge remove <player> <badgeId>
```

### Via achievement reward
Badges can be granted automatically when a player completes an achievement. See [Rewards](Rewards).

### Via the Developer API
```java
api.grantBadge(player, "veteran");
api.revokeBadge(player, "veteran");
```

---

## Chat hover (pinned badges)

Players can pin up to **3 badges** to their chat hover tooltip. Clicking a badge in the profile GUI pins or unpins it.

Pinned badges are shown in the chat hover under a **Badges** header whenever the player sends a message.

Admins can manage pins via the profile GUI on behalf of players.

---

## Using badges as prerequisites

Achievements can require a player to hold specific badges before becoming available:

```yaml
# In your achievement .yml
required-badges:
  - veteran
  - supporter
```

This is also how CHAIN achievements can gate on badge ownership.

---

## Points of note

- Badge IDs are **case-insensitive** when specified in commands and reward files.
- Badges are permanently stored in the database. Revoking a badge removes it from both the in-memory profile and the database.
- If a badge file is deleted after a player has already earned it, the badge remains in the database but won't display properly in the GUI (missing config). Always keep badge files for badges that have been granted.