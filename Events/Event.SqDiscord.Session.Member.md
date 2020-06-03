# Description

Discord member event

# Example

```squirrel
session.Bind(SqDiscordEvent.Member, this, onMember);

function onMember(serverID, member);
```

* **Parameters**:
	* **serverID** `string`
	* **member** [`SqDiscord.ServerMember`](Class.SqDiscord.ServerMember)
