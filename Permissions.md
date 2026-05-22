| Permission | Default | Description |
|---|---|---|
| `dplayerprofiles.use` | Everyone | Use basic commands: `/profile`, `/achievements`, `/dp me`, `/dp private` |
| `dplayerprofiles.profile.others` | Everyone | View another player's profile via `/profile <player>` |
| `dplayerprofiles.view.others.achievements` | OP | See the Achievements button when browsing *another* player's profile GUI |
| `dplayerprofiles.profile.bypass-private` | OP | View profiles that are set to private |
| `dplayerprofiles.admin` | OP | All admin subcommands: reload, reset, complete, badge give/remove, rewards editor, language |

---

## Category permissions

You can lock entire achievement categories behind a custom permission node. Players without the node cannot see or make progress in that category.

Configure in `config.yml`:

```yaml
category-permissions:
  pvp: dplayerprofiles.category.pvp
  secret: dplayerprofiles.category.secret
```

Any category name can be used as a key. Assign the corresponding permission to groups via your permissions plugin (e.g. LuckPerms).

---

## Per-achievement permissions

Individual achievements can also require a specific permission node:

```yaml
# In your achievement .yml file
permission: "myserver.vip"
```

Players without this node cannot see or progress the achievement. Leave the field empty (or omit it) for no restriction.