# Description

Gets [Channel](Class.SqDiscord.Channel) instance from the internal cache

# Specifications

* **Aliases**:
```D
SqDiscord.Session.GetOtherChannel
```
* **Signature**:
```D
(channelID);
```
* **Parameters**:
	* **channelID** `string` *Discord's channel ID available to the bot*
* **Return**:
	* [`Channel`](Class.SqDiscord.Channel) An instance of `Channel` object
* **Throws**:
	* None

# Note
This function is only used to get non-guild channels. Guild channels can be obtained through [`GetGuild`](Function.SqDiscord.Session.GetGuild)

