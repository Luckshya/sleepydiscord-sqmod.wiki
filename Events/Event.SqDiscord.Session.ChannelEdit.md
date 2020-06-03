# Description

Discord channel edit event

# Example

```squirrel
session.Bind(SqDiscordEvent.ChannelEdit, this, onChannelEdit);

function onChannelEdit(channel);
```

* **Parameters**:
	* **message** [`SqDiscord.Channel`](Class.SqDiscord.Channel)
