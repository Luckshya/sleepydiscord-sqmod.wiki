# Description

Get role name associated with role ID

# Specifications

* **Aliases**:
```D
SqDiscord.Session.GetRoleName
```
* **Signature**:
```D
(serverID, roleID);
```
* **Parameters**:
	* **serverID** `string` *Server/Guild ID*
	* **roleID** `string` *Role ID*
* **Return**:
	* `string` Asked role name or `null`
* **Throws**:
	* Not available

# Note
This will only return the correct result if [**InternalCacheEnabled**](Property.SqDiscord.Session.InternalCacheEnabled) is set to `true`
