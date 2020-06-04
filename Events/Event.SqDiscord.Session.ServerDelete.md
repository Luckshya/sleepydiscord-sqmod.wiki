# Description

Discord server delete event

# Example

```squirrel
session.Bind(SqDiscordEvent.ServerDelete, this, onServerDelete);

function onServerDelete(server);
```

* **Parameters**:
	* **server** [`SqDiscord.Server`](Class.SqDiscord.Server)
