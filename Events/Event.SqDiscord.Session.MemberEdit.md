# Description

Discord member edit event

# Example

```squirrel
session.Bind(SqDiscordEvent.MemberEdit, this, onMemberEdit);

function onMemberEdit(serverID, user, roles, nick);
```

* **Parameters**:
	* **serverID** `string`
	* **user** [`SqDiscord.User`](Class.SqDiscord.User)
	* **roles** `array` *An array containing roleIDs of user as `string`
	* **nick** `string`
