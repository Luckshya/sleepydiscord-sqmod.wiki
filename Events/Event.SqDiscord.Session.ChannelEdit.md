# Description

Discord channel edit event

# Example

```squirrel
session.Bind(SqDiscordEvent.ChannelEdit, this, onChannelEdit);

function onChannelEdit(channel);
```

* **Parameters**:
	* **channel** [`SqDiscord.Channel`](Class.SqDiscord.Channel)
