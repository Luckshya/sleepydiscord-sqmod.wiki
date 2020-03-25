# Event [onDiscord_Message](https://github.com/Luckshya/sleepydiscord-sqmod/wiki/onDiscord_Message)

```squirrel
function onDiscord_Message(session, channelID, author, authorNick, authorID, roles, message);
```
Called when a message is received by an accessible channel to bot.

## Parameters
* `session` - [`Session`](https://github.com/Luckshya/sleepydiscord-sqmod/wiki/Session)
* `channelID` - `string`
* `author` - `string`
* `authorNick` - `string`
* `authorID` - `string`
* `roles` - `array`
* `message` - `string`
