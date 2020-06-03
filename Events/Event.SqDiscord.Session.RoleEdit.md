# Description

Discord role edit event

# Example

```squirrel
session.Bind(SqDiscordEvent.RoleEdit, this, onRoleEdit);

function onRoleEdit(serverID, role);
```

* **Parameters**:
	* **serverID** `string`
	* **role** [`SqDiscord.Role`](Class.SqDiscord.Role)