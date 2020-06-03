# Description

Discord role delete event

# Example

```squirrel
session.Bind(SqDiscordEvent.RoleDelete, this, onRoleDelete);

function onRoleDelete(serverID, roleID);
```

* **Parameters**:
	* **serverID** `string`
	* **roleID** `string`