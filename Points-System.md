The points system gives players a secondary long-term progression goal alongside achievements. Every achievement can award a configurable number of points on completion, and those points unlock **nodes** along a linear path - each node can carry its own reward.

---

## How it works

1. A player completes an achievement that has `points: N` set in its yml file.
2. Their total point balance increases by N.
3. When their balance crosses the threshold for the next node (`points-per-node × node number`), that node is unlocked and its rewards are fired.
4. Players can view their progress via the **Points** button on their profile GUI.

---

## Configuration (config.yml)

```yaml
points:
  enabled: true
  points-per-node: 100    # Points required to advance one node
  node-count: 50          # Total number of nodes in the path
  milestone-interval: 10  # Every Nth node is rendered as a milestone (0 = none)
```

Set `enabled: false` to hide the Points button from the profile GUI entirely.

---

## Setting point values on achievements

In your achievement `.yml`:

```yaml
points: 10    # Award 10 points on completion. 0 = no points.
```

Achievements with `points: 0` (or the field omitted) contribute nothing to the path.

---

## Node rewards

Node rewards are configured in `rewards.yml` using the IDs `points_node_0`, `points_node_1`, … (zero-indexed, so node 1 = `points_node_0`).

```yaml
points_node_0:
  commands:
    - "give {player} iron_ingot 10"

points_node_4:
  commands:
    - "eco give {player} 500"

points_node_9:            # 10th node - milestone if milestone-interval: 10
  badges:
    - "ten_nodes_badge"
  commands:
    - "eco give {player} 2000"
```

You can also edit node rewards in-game: open the Points GUI, click a node, and use the reward editor (requires `dplayerprofiles.admin`).

---

## Milestones

When `milestone-interval` is set to a value greater than 0, every Nth node is rendered with a special milestone icon in the GUI and marked with a ✦ indicator in the lore. Use this to visually highlight major reward tiers.

```yaml
points:
  milestone-interval: 10   # Nodes 10, 20, 30, 40, 50 are milestones
```

Set to `0` to disable milestone rendering.

---

## PlaceholderAPI

The points system does not currently expose a `%dpp_points%` placeholder directly, but total achievements completed (`%dpp_achievements_completed%`) can be used to infer rough progress. A dedicated points placeholder may be added in a future release.
