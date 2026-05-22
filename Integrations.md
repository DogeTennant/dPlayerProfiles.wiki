dPlayerProfiles automatically detects and hooks into any of the following plugins if they are present on the server. All integrations are **soft-dependencies** - the plugin loads and runs normally if none of them are installed.

Run `/dp reload` after enabling a new integration plugin (a full server restart is more reliable for plugins that register events early).

---

## PlaceholderAPI

Registers `%dpp_*%` placeholders for use in scoreboards, tab lists, and other plugins.  
See [PlaceholderAPI](PlaceholderAPI) for the full placeholder list.

---

## CoreProtect

**Purpose:** Anti-farming for `BLOCK_BREAK` and `BLOCK_PLACE` achievements.

When enabled, the plugin queries CoreProtect's log before crediting a block event. If the same block was previously placed (for break achievements) or broken (for place achievements) within the configured time window, the event is ignored.

**Config:**
```yaml
coreprotect:
  enabled: true
  lookup-time: 0   # Hours of history to check. 0 = all time.
```

Requires CoreProtect API v9+. If the API is unavailable, a warning is logged and the integration is skipped.

---

## MythicMobs

**Trigger:** `MYTHICMOBS_KILL`

Fires when a player kills a MythicMobs mob.

```yaml
trigger:
  type: MYTHICMOBS_KILL
  target: SkeletonKing   # Internal mob name (case-insensitive). Use * for any.
  count: 10
```

---

## mcMMO

**Trigger:** `MCMMO_LEVEL_UP`

Fires when a player's mcMMO skill level increases. Uses **SET semantics** - `count` is the target level, not the number of level-ups.

```yaml
trigger:
  type: MCMMO_LEVEL_UP
  target: MINING   # mcMMO skill name. Use * for any skill.
  count: 100       # Complete when the player reaches level 100.
```

---

## AuraSkills

**Trigger:** `AURASKILLS_LEVEL_UP`

Fires when a player's AuraSkills skill level increases. Uses **SET semantics**.

```yaml
trigger:
  type: AURASKILLS_LEVEL_UP
  target: mining   # AuraSkills skill key (lowercase). Use * for any.
  count: 50
```

---

## Jobs Reborn

**Triggers:** `JOBS_LEVEL_UP`, `JOBS_JOIN`

`JOBS_LEVEL_UP` uses **SET semantics** - `count` is the target job level.

```yaml
# Level up trigger
trigger:
  type: JOBS_LEVEL_UP
  target: Miner    # Job name. Use * for any job.
  count: 30

# Join trigger
trigger:
  type: JOBS_JOIN
  target: '*'
  count: 1
```

---

## FluxShops

**Triggers:** `SHOP_BUY`, `SHOP_SELL`, `SHOP_CREATE`

```yaml
# Buy trigger
trigger:
  type: SHOP_BUY
  target: DIAMOND   # Material name. Use * for any item.
  count: 64

# Sell trigger
trigger:
  type: SHOP_SELL
  target: '*'
  count: 1000

# Create a shop
trigger:
  type: SHOP_CREATE
  target: '*'
  count: 1
```

> If FluxShops is loaded but not enabled when dPlayerProfiles starts, the integration is skipped with a warning. Fix any FluxShops startup errors and restart.

---

## EliteMobs

**Triggers:** `ELITEMOBS_KILL`, `ELITEMOBS_DUNGEON_COMPLETE`, `ELITEMOBS_ARENA_COMPLETE`, `ELITEMOBS_QUEST_COMPLETE`

```yaml
trigger:
  type: ELITEMOBS_DUNGEON_COMPLETE
  target: '*'   # Dungeon name or * for any.
  count: 5
```

---

## CrazyCrates

**Trigger:** `CRATE_OPEN`

```yaml
trigger:
  type: CRATE_OPEN
  target: Legendary   # Crate file name without .yml extension. Use * for any.
  count: 50
```

---

## ShopGUI+

ShopGUI+ is listed as a soft-dependency for potential future buy/sell triggers. No dedicated trigger type is implemented yet - use `SHOP_BUY`/`SHOP_SELL` with FluxShops for now.

---

## OneInTheChamberReborn (OITC)

**Triggers:** `OITC_KILL`, `OITC_WIN`

```yaml
trigger:
  type: OITC_WIN
  target: '*'   # Arena name or * for any arena.
  count: 10
```

---

## dTournaments

**Trigger:** `TOURNAMENT_WIN`

```yaml
trigger:
  type: TOURNAMENT_WIN
  target: '*'   # Tournament config ID or * for any.
  count: 5
```

---

## PinataParty

**Trigger:** `PINATA_KILL`

Fires when a player hits a pinata at least once during an event (credit is given even if they don't deal the killing blow).

```yaml
trigger:
  type: PINATA_KILL
  target: '*'
  count: 20
```

---

## Duels

**Triggers:** `DUEL_WIN`, `DUEL_KILL`

`DUEL_KILL` only fires when the opponent is defeated (not on forfeit/disconnect).

```yaml
trigger:
  type: DUEL_WIN
  target: '*'   # Kit name or * for any kit.
  count: 25
```