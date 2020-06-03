# Description

Discord error event

# Example

```squirrel
session.Bind(SqDiscordEvent.Error, this, onError);

function onError(errorCode, errorMessage);
```

* **Parameters**:
	* **errorCode** `string`
	* **errorMessage** `string`

# Note
It is only called when [ErrorEventEnabled](Enum.SqDiscordEvent) is set to `true`
