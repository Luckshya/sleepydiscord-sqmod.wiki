# Description

Discord role event

# Example

```squirrel
session.Bind(SqDiscordEvent.Role, this, onRole);

function onRole(serverID, role);
```

* **Parameters**:
	* **serverID** `string`
	* **role** [`SqDiscord.Role`](Class.SqDiscord.Role)