# Description

Discord guild event

# Example

```squirrel
session.Bind(SqDiscordEvent.Guild, this, onGuild);

function onGuild(guild);
```

* **Parameters**:
	* **guild** [`SqDiscord.Guild`](Class.SqDiscord.Guild)