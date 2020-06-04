# Description

Discord server edit event

# Example

```squirrel
session.Bind(SqDiscordEvent.ServerEdit, this, onServerEdit);

function onServerEdit(server);
```

* **Parameters**:
	* **server** [`SqDiscord.Server`](Class.SqDiscord.Server)
