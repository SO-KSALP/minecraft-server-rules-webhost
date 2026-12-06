# SO Server

## Server Health
- **Server Health Dashboard:** https://spark.lucko.me/bqyDzjS5kg

---

## Pre-Launch Setup

- Deactivate the End
- Increase maximum player count
- (Optional) Install maintenance plugin
- Fill the whitelist
- Distribute the server URL to students

---

## Launch Checklist

Execute the following commands when launching the server:

```mcfunction
/gamerule spawn_monsters true
/worldborder set 30000000
```

Approximately 15 minutes after launch:

```mcfunction
/gamerule pvp true
```

---

## Events

- **End Event**
- **Contests**
- **Skill-Based Tournament**

---

## Moderator Guide

### LightBans
#### Main Moderation
| `/mod <player>` | Open moderation GUI |
| `/check <player>` | View active moderation history |
#### Other Commands
| Command | Description |
|---|---|
| `/warn <reason>` | Warn a player |
| `/ban <time> <reason>` | Ban a player |
| `/mute <time> <reason>` | Mute a player |
| `/unban <player>` | Remove a ban |
| `/unmute <player>` | Remove a mute |
| `/unwarn <player>` | Remove a warning |

### Prism (Anti-grief)

| Command | Description |
|---|---|
| `/pr lookup` | Look up block and player activity |
| `/pr preview-rollback a:<break/death> since:<time>` | Preview a rollback |
| `/pr preview-apply` | Apply the previewed rollback |

---

## Emergency Procedures

| Command | Description |
|---|---|
| `/tick freeze` | Freeze server ticks |
| `/maintenance on` | Enable maintenance mode |
| `/minecraft:kick @a` | Kick all players |

---