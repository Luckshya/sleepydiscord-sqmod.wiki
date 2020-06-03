# Description

Discord member remove event

# Example

```squirrel
session.Bind(SqDiscordEvent.MemberRemove, this, onMemberRemove);

function onMemberRemove(serverID, user);
```

* **Parameters**:
	* **serverID** `string`
	* **user** [`SqDiscord.User`](Class.SqDiscord.User)
