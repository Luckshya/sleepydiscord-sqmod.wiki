# Description

Discord guild edit event

# Example

```squirrel
session.Bind(SqDiscordEvent.GuildEdit, this, onGuildEdit);

function onGuildEdit(guild);
```

* **Parameters**:
	* **guild** [`SqDiscord.Guild`](Class.SqDiscord.Guild)