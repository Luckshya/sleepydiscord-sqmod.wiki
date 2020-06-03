# Description

Discord disconnect event

# Example

```squirrel
session.Bind(SqDiscordEvent.Disconnect, this, onDisconnect);

function onDisconnect();
```

# Note
It is called when discord bot disconnects i.e will also be called if reconnect happens (disconnect + connect)
