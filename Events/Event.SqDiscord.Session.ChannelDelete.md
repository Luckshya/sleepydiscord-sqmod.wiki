# Description

Discord channel delete event

# Example

```squirrel
session.Bind(SqDiscordEvent.ChannelDelete, this, onChannelDelete);

function onChannelDelete(channel);
```

* **Parameters**:
	* **channel** [`SqDiscord.Channel`](Class.SqDiscord.Channel)
