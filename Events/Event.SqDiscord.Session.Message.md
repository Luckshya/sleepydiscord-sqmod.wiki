# Description

Discord message event

# Example

```squirrel
session.Bind(SqDiscordEvent.Message, this, onMessage);

function onMessage(message);
```

* **Parameters**:
	* **message** [`SqDiscord.Message`](Class.SqDiscord.Message)
