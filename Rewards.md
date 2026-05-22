Achievement rewards are stored in `plugins/dPlayerProfiles/rewards.yml`. They can be edited directly in the file **or** via the in-game GUI editor.

---

## Reward types

| Type | Description |
|---|---|
| **Command** | Runs a console command when the achievement is completed. Use `{player}` as a placeholder for the player's name. |
| **Item** | Gives the player one or more items. |
| **Badge** | Grants a badge (by ID) to the player. |

---

## rewards.yml format

```yaml
zombie_slayer:
  commands:
    - "give {player} diamond 5"
    - "eco give {player} 500"
  items:
    # Items are stored as serialised Bukkit ItemStack objects.
    # The easiest way to add items is via the in-game GUI editor.
  badges:
    - "undead_hunter"

combat_master:
  commands:
    - "say {player} has become a Combat Master!"
  badges:
    - "combat_master_badge"
```

Rewards for a given achievement are fired in the order: commands → items → badges.

---

## In-game reward editor

Run `/dp rewards <achievementId>` to open the GUI editor for an achievement. The editor lets you:

- **Add a command** - type the command in chat (without the leading `/`)
- **Add an item** - hold the item in your main hand and click the slot
- **Add a badge** - type the badge ID in chat
- **Clear all rewards** - one-click clear button

Changes are saved to `rewards.yml` immediately and take effect for the next completion. No reload needed.

> You need the `dplayerprofiles.admin` permission to use the reward editor.

---

## Points node rewards

The points progression path also supports rewards. Node rewards are stored in `rewards.yml` with IDs `points_node_0`, `points_node_1`, etc. (zero-indexed).

They follow the same format:

```yaml
points_node_0:
  commands:
    - "give {player} iron_ingot 10"
points_node_9:            # 10th node (milestone if milestone-interval: 10)
  badges:
    - "milestone_badge"
  commands:
    - "eco give {player} 1000"
```

Edit node rewards via the in-game GUI by clicking the node in the Points GUI (requires admin permission).

---

## Command placeholders

| Placeholder | Value |
|---|---|
| `{player}` | The completing player's name |

Commands are run as the **console** (not as the player), so they have full server permissions.