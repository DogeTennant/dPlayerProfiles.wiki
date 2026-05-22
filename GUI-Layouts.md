dPlayerProfiles uses YAML-driven GUI layouts stored in `plugins/dPlayerProfiles/`. Each layout file defines the title, size, static items, fill material, and dynamic components of a GUI screen.

Default layout files: `profile.yml`, `leaderboard.yml`.

Run `/dp reload` after editing layout files.

---

## Layout file structure

```yaml
id: profile           # Unique ID used internally to open the GUI.
title: "&8{player}'s Profile"  # Inventory title. Supports color codes and {player}.
rows: 6               # Inventory rows (1–6).

# Filler item placed in all otherwise empty slots.
fill:
  material: GRAY_STAINED_GLASS_PANE
  name: " "

# Static decorative items.
items:
  - slot: 4
    material: PLAYER_HEAD
    name: "&6{player}"
    lore:
      - "&7Playtime: {playtime}"
      - "&7Achievements: {achievements_completed}/{achievements_total}"

# Dynamic, interactive components.
components:
  - type: achievements
    slots: [10, 11, 12, 13, 14, 15, 16]
    filter: all       # all | completed | incomplete | category:<name>
    sort: name        # name | progress | completed_at
```

---

## Component types

### `achievements`

Renders a paginated list of achievements.

```yaml
- type: achievements
  slots: [10, 11, 12, 13, 14, 15, 16, 19, 20, 21, 22, 23, 24, 25]
  filter: all          # all | completed | incomplete | category:<name> | dynamic
  sort: name           # name | progress | completed_at
```

`filter: dynamic` shows only achievements matching the currently selected category (set by a `category-selector` component).

### `badges`

Renders the player's earned badges with pin/unpin click support.

```yaml
- type: badges
  slots: [28, 29, 30, 31, 32, 33, 34]
  empty-material: GRAY_CONCRETE
  empty-name: "&7No badges yet"
```

### `leaderboard`

Renders leaderboard entries fetched asynchronously from the database. Clicking an entry can open another GUI.

```yaml
- type: leaderboard
  slots: [10, 11, 12, 13, 14, 15, 16, 19, 20, 21]
  click-action: open-gui:profile   # Opens the named GUI layout for the clicked player.
```

### `category-selector`

Renders available achievement categories as clickable items that filter the `achievements` component.

```yaml
- type: category-selector
  slots: [1, 2, 3, 4, 5, 6, 7]
```

### `points`

Renders the points progress path. Opens the Points GUI when clicked.

```yaml
- type: points
  slots: [45]
```

---

## Static item fields

| Field | Description |
|---|---|
| `slot` | Inventory slot (0-based) |
| `material` | Bukkit Material name |
| `name` | Display name (supports color codes) |
| `lore` | List of lore lines |
| `glow` | `true` to add an enchantment glow effect |

### Static item placeholders

Some layout placeholders are replaced with profile data when the GUI renders:

| Placeholder | Value |
|---|---|
| `{player}` | Player's name |
| `{playtime}` | Formatted playtime (Xd Xh Xm) |
| `{achievements_completed}` | Completed achievements count |
| `{achievements_total}` | Total defined achievements |
| `{badges_count}` | Badge count |
| `{login_streak}` | Current login streak |

---

## Tips

- Slots are 0-indexed. A 6-row inventory has slots 0–53.
- The `fill` item is placed in every slot **not** claimed by a static item or a component slot.
- Component slot lists can overlap with static item slots - components take priority.
- To create a custom GUI screen (e.g. a category sub-menu), create a new `.yml` file with a unique `id` and reference it via `click-action: open-gui:<id>` in another component.