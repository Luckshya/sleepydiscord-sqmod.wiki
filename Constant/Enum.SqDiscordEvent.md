# Introduction

Specifies type of Discord event.

# Specifications

```D
enum SqDiscordEvent
```

----

* General Events

| Name | Type | Description |
|---|---|---|
| **Ready** | `integer` | Discord session is ready |
| **Message** | `integer` | Discord bot received a message |
| **Quit** | `integer` | Discord bot has quit |
| **Disconnect** | `integer` | Discord bot has disconnected/reconnected (disconnect + connect) |

---

* Cache Events

| Name | Type | Description |
|---|---|---|
| **Guild** | `integer` | Bot joined a guild |
| **GuildEdit** | `integer` | Some guild edited |
| **GuildDelete** | `integer` | Bot left a guild |
| **Channel** | `integer` | Bot joined a new channel (guild or non-guild) |
| **ChannelEdit** | `integer` | Some channel edited |
| **ChannelDelete** | `integer` | Some channel deleted |
| **Member** | `integer` | Guild member joined |
| **MemberEdit** | `integer` | Guild memebr edited |
| **MemberRemove** | `integer` | Guild member remove |
| **Role** | `integer` | Guild role added |
| **RoleEdit** | `integer` | Guild role edited |
| **RoleDelete** | `integer` | Guild role deleted |
| **UserEdit** | `integer` | Any discord user edited |