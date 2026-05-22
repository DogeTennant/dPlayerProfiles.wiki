Each achievement is defined in its own `.yml` file inside `plugins/dPlayerProfiles/achievements/`. The filename is ignored - the `id` field is the unique identifier.

After adding or editing files, run `/dp reload` to apply changes.

---

## Full achievement file reference

```yaml
# Unique identifier used in commands and as a foreign key for rewards/prerequisites.
id: zombie_slayer

# Display name shown in the GUI. Supports legacy & color codes and MiniMessage.
display-name: "&2Zombie Slayer"

# Short description shown in the GUI lore.
description: "Kill 100 zombies"

# Item material used as the icon in the GUI (Bukkit Material name).
icon: ROTTEN_FLESH

# Optional category. Players can filter achievements by category.
# Remove or leave empty for no category.
category: combat

# Group key for progression series. Achievements with the same group in the same
# category are rendered in a connected row in the GUI (e.g. Mining I → Mining II → Mining III).
group: zombie_kills

# Achievement IDs that must be completed before this one becomes available.
requires: []

# Badge IDs the player must hold before this achievement becomes available.
required-badges: []

# Optional permission node. Leave empty for no restriction.
permission: ""

# If true, the achievement is hidden in the GUI until the player completes it.
hidden: false

# Icon shown for hidden achievements before they are revealed.
# Defaults to GRAY_CONCRETE if omitted or invalid.
hidden-icon: GRAY_CONCRETE

# Points awarded on completion. Used by the points system.
points: 10

# If true, a server-wide broadcast is sent on completion.
# The completing player always receives a personal notification regardless.
broadcast: false

# What automatically triggers progress toward this achievement.
trigger:
  type: MOB_KILL
  target: ZOMBIE   # Entity type name. Use * for any mob.
  count: 100       # Progress threshold to complete the achievement.
```

---

## Trigger types

### Vanilla game events

| Type | `target` | `count` | Notes |
|---|---|---|---|
| `MOB_KILL` | Entity type name (e.g. `ZOMBIE`) or `*` | Kills required | Increments by 1 per kill |
| `PLAYER_KILL` | `*` (target unused) | Kills required | Increments by 1 per PvP kill |
| `BLOCK_BREAK` | Material name (e.g. `DIAMOND_ORE`) or `*` | Blocks required | Integrates with CoreProtect anti-farm |
| `BLOCK_PLACE` | Material name or `*` | Blocks required | Integrates with CoreProtect anti-farm |
| `FISH` | `*` | Catches required | Fires on successful fishing |
| `CRAFT` | Material name or `*` | Items crafted required | |
| `TIME_PLAYED` | `*` | Seconds required | Respects anti-AFK setting |
| `LOGIN_STREAK` | `*` | Streak days required | **SET semantics**: count is checked against the current streak value |
| `LOGIN_COUNT` | `*` | Total logins required | Increments by 1 each login |
| `MANUAL` | - | - | Never auto-triggers; complete via `/dp complete` or the API |
| `CHAIN` | - | - | Auto-completes when all `requires` achievements **and** `required-badges` are satisfied |

### Integration triggers

> These require the corresponding plugin to be installed. See [Integrations](Integrations).

| Type | `target` | `count` | Plugin |
|---|---|---|---|
| `MYTHICMOBS_KILL` | MythicMobs internal mob name or `*` | Kills required | MythicMobs |
| `MCMMO_LEVEL_UP` | mcMMO skill name (e.g. `MINING`) or `*` | Target level | mcMMO - **SET semantics** |
| `AURASKILLS_LEVEL_UP` | AuraSkills skill key (e.g. `mining`) or `*` | Target level | AuraSkills - **SET semantics** |
| `JOBS_LEVEL_UP` | Jobs Reborn job name or `*` | Target level | Jobs Reborn - **SET semantics** |
| `JOBS_JOIN` | Job name or `*` | Jobs joined | Jobs Reborn |
| `SHOP_BUY` | Material name or `*` | Purchases required | FluxShops |
| `SHOP_SELL` | Material name or `*` | Sales required | FluxShops |
| `SHOP_CREATE` | `*` | Shops created | FluxShops |
| `ELITEMOBS_KILL` | Entity type name or `*` | Kills required | EliteMobs |
| `ELITEMOBS_DUNGEON_COMPLETE` | Dungeon name or `*` | Completions required | EliteMobs |
| `ELITEMOBS_ARENA_COMPLETE` | Arena name or `*` | Completions required | EliteMobs |
| `ELITEMOBS_QUEST_COMPLETE` | Quest name or `*` | Completions required | EliteMobs |
| `CRATE_OPEN` | Crate file name (no `.yml`) or `*` | Opens required | CrazyCrates |
| `PINATA_KILL` | `*` | Pinatas hit | PinataParty |
| `OITC_KILL` | Arena name or `*` | Kills required | OneInTheChamberReborn |
| `OITC_WIN` | Arena name or `*` | Wins required | OneInTheChamberReborn |
| `TOURNAMENT_WIN` | Tournament config ID or `*` | Wins required | dTournaments |
| `DUEL_WIN` | Kit name or `*` | Wins required | Duels |
| `DUEL_KILL` | Kit name or `*` | Kills required | Duels |

> **SET semantics**: For `MCMMO_LEVEL_UP`, `JOBS_LEVEL_UP`, and `AURASKILLS_LEVEL_UP` the `count` field is compared against the player's **current level**, not incremented. Set `count: 50` to complete when they reach level 50.

---

## CHAIN achievements

A `CHAIN` achievement auto-completes the moment all of its prerequisites are satisfied - no game event required.

```yaml
id: combat_master
display-name: "&cCombat Master"
description: "Complete all combat achievements"
icon: NETHERITE_SWORD
category: combat
requires:
  - zombie_slayer
  - skeleton_sniper
  - creeper_survivor
trigger:
  type: CHAIN
rewards:
  # Defined in rewards.yml or via /dp rewards combat_master
```

The plugin checks all CHAIN achievements automatically after every achievement or badge grant.

---

## Groups (progression series)

Achievements with the same `group` value **within the same category** are rendered as a connected row in the GUI, making tier progressions (e.g. Miner I → Miner II → Miner III) visually clear.

```yaml
# achievements/miner_1.yml
id: miner_1
group: mining_tier
category: mining
requires: []
trigger:
  type: BLOCK_BREAK
  target: STONE
  count: 100

# achievements/miner_2.yml
id: miner_2
group: mining_tier
category: mining
requires: [miner_1]
trigger:
  type: BLOCK_BREAK
  target: STONE
  count: 1000
```

---

## Hidden achievements

Set `hidden: true` to conceal an achievement until the player completes it. The `hidden-icon` material is displayed in its place.

```yaml
hidden: true
hidden-icon: GRAY_CONCRETE
```

---

## Rewards

Rewards are configured separately. See [Rewards](Rewards).