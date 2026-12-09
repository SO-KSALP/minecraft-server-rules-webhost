# SO Server

**Server Health Dashboard:** https://spark.lucko.me/bqyDzjS5kg

## Pre-Launch Setup

*Setup Completed, server ready*

## Launch Checklist

Opening Server: `/mt off`

Execute the following commands when launching the server:

```mcfunction
/gamerule spawn_monsters true
/worldborder set 30000000
/time resume
```

Approximately 15 minutes after launch:

```mcfunction
/gamerule pvp true
```


## Events

- **End Event**
- **Contests**
- **Skill-Based Tournament**

## Moderator Guide

### LightBans
#### Main Moderation
`/mod <player>` -  Open moderation GUI

`/check <player>` - View active moderation history
#### Other Commands

| Command | Description |
|---|---|
| `/warn [reason]` | Warn a player |
| `/ban [time] [reason]` | Ban a player |
| `/mute [time] [reason]` | Mute a player |
| `/unban [player]` | Remove a ban |
| `/unmute [player]` | Remove a mute |
| `/unwarn [player]` | Remove a warning |

### Prism (Anti-grief)

| Command | Description |
|---|---|
| `/pr lookup` | Look up block and player activity |
| `/pr preview-rollback a:<break/death> since:<time>` | Preview a rollback |
| `/pr preview-apply` | Apply the previewed rollback |


## Emergency Procedures

| Command | Description |
|---|---|
| `/tick freeze` | Freeze server ticks |
| `/mt on` | Enable maintenance mode |
| `/minecraft:kick @a` | Kick all players |

