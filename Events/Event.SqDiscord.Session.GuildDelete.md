# Description

Discord guild delete event

# Example

```squirrel
session.Bind(SqDiscordEvent.GuildDelete, this, onGuildDelete);

function onGuildDelete(guild);
```

* **Parameters**:
	* **guild** [`SqDiscord.Guild`](Class.SqDiscord.Guild)