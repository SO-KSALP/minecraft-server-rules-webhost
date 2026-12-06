markdown

````markdown

# SO Server

## Server Health
- **Server Health Dashboard:** https://spark.lucko.me/bqyDzjS5kg

---

## Pre-Launch Setup

- [ ] Deactivate the End
- [ ] Increase maximum player count
- [ ] (Optional) Install maintenance plugin
- [ ] Fill the whitelist
- [ ] Distribute the server URL to students

---

## Launch Checklist

Execute the following commands when launching the server:

```mcfunction
/gamerule spawn_monsters true
/worldborder set 30000000
```

### Delayed Launch Commands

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

| Command | Description |
|---|---|
| `/mod <player>` | Open moderation GUI |
| `/check <player>` | View active moderation history |
| `/warn <reason>` | Warn a player |
| `/ban <time> <reason>` | Ban a player |
| `/mute <time> <reason>` | Mute a player |
| `/unban <player>` | Remove a ban |
| `/unmute <player>` | Remove a mute |
| `/unwarn <player>` | Remove a warning |

### Prism – Rollbacks & Investigation

| Command | Description |
|---|---|
| `/pr lookup` | Look up block and player activity |
| `/pr preview-rollback a:<break/death> since:<time>` | Preview a rollback |
| `/pr preview-apply` | Apply the previewed rollback |

**Recommended workflow:**
1. Run a lookup to investigate the incident.
2. Preview the rollback.
3. Verify the changes.
4. Apply the rollback.

---

## Emergency Procedures

| Command | Description |
|---|---|
| `/tick freeze` | Freeze server ticks |
| `/maintenance on` | Enable maintenance mode |
| `/minecraft:kick @a` | Kick all players |

### Emergency Response Workflow

1. Freeze server ticks if necessary.
2. Enable maintenance mode.
3. Kick all players if required.
4. Investigate the issue.
5. Resolve the problem before reopening the server.

---

## Quick Reference

### Launch
```mcfunction
/gamerule spawn_monsters true
/worldborder set 30000000
/gamerule pvp true
```

### Emergency
```mcfunction
/tick freeze
/maintenance on
/minecraft:kick @a
```

### Moderation
```text
/mod <player>
/check <player>
/warn <reason>
/ban <time> <reason>
/mute <time> <reason>
```

---

````