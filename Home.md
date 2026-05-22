# dPlayerProfiles Wiki

> **Player retention plugin for Paper 1.21+ - profiles, achievements, badges, a points path, and deep third-party integrations, all driven by YAML and an in-game GUI.**

---

## What is dPlayerProfiles?

dPlayerProfiles is a comprehensive player-retention plugin designed for Paper/Spigot 1.21 servers. It gives every player a rich, browsable profile page populated with:

- **Achievements** - auto-tracked via game events or completed manually by admins
- **Badges** - collectible titles that can be pinned to a player's chat hover
- **A Points Path** - a linear progression system where completed achievements award points that unlock node rewards
- **A Leaderboard** - ranked by achievements completed and badge count
- **Profile privacy controls** - players can hide their profile from others

All content (achievements, badges, GUI layouts, rewards) is defined in YAML files. No coding required to create new content.

---

## Feature Highlights

| Feature | Details |
|---|---|
| **30+ trigger types** | MOB_KILL, BLOCK_BREAK, TIME_PLAYED, LOGIN_STREAK, CHAIN, and many more |
| **Integration hooks** | MythicMobs, mcMMO, AuraSkills, EliteMobs, Jobs Reborn, FluxShops, CrazyCrates, ShopGUI+, Duels, OITC, dTournaments, PinataParty, CoreProtect |
| **In-game reward editor** | Edit achievement rewards live via a GUI - no file editing required |
| **PlaceholderAPI support** | Expose profile data to scoreboards, tab lists, and other plugins |
| **SQLite & MySQL** | Choose your storage backend; HikariCP connection pooling for MySQL |
| **Multi-language** | Swap languages per server reload; fully customisable message files |
| **Anti-AFK** | Prevents AFK farming of time-played achievements |
| **CoreProtect anti-farm** | Prevents block break/place achievement farming |
| **Developer API** | Query profiles, increment progress, and grant badges from your own plugin |

---

## Quick Navigation

| Page | Description |
|---|---|
| [Commands](Commands) | Every command and subcommand |
| [Permissions](Permissions) | Permission nodes and their defaults |
| [Configuration](Configuration) | `config.yml` reference |
| [Achievements](Achievements) | Creating achievements and all trigger types |
| [Badges](Badges) | Creating and managing badges |
| [Rewards](Rewards) | Reward types and `rewards.yml` format |
| [Points System](Points-System) | How the points path works |
| [GUI Layouts](GUI-Layouts) | Customising profile/leaderboard GUIs |
| [Integrations](Integrations) | Third-party plugin hooks |
| [PlaceholderAPI](PlaceholderAPI) | Available `%dpp_*%` placeholders |
| [Developer API](Developer-API) | Using dPlayerProfiles from your own plugin |

---

## Requirements

- **Paper** (or a fork) 1.21+
- **Java** 21+
- All third-party integrations are **optional** soft-dependencies