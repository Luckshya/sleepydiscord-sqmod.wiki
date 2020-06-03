# Welcome to the sleepydiscord-sqmod wiki!

---

## Global Functions

* [Regex_Match](Function.Regex_Match)

---

## Constants

- `enum` [SqDiscordEvent](Enum.SqDiscordEvent)
- `enum` [SqDiscordChanType](Enum.SqDiscordChanType)
- `enum` [SqDiscordMsgType](Enum.SqDiscordMsgType)

---

## Discord Types

* `table` SqDiscord

    * `class` [Session](Class.SqDiscord.Session)
    * `class` [Guild](Class.SqDiscord.Guild)
    * `class` [Channel](Class.SqDiscord.Channel)
    * `class` [User](Class.SqDiscord.User)
    * `class` [ServerMember](Class.SqDiscord.ServerMember)
    * `class` [Role](Class.SqDiscord.Role)
    * `class` [Message](Class.SqDiscord.Message)
    * `table` [Embed](Table.SqDiscord.Embed)

---

## Discord Session Events

* Generic Events

	* `Function` [Ready](Event.SqDiscord.Session.Ready)
	* `Function` [Error](Event.SqDiscord.Session.Error)
	* `Function` [Message](Event.SqDiscord.Session.Message)
	* `Function` [Disconnect](Event.SqDiscord.Session.Disconnect)
	* `Function` [Quit](Event.SqDiscord.Session.Quit)

* Cache Events

	* `Function` [Server](Event.SqDiscord.Session.Server)
	* `Function` [ServerEdit](Event.SqDiscord.Session.ServerEdit)
	* `Function` [ServerDelete](Event.SqDiscord.Session.ServerDelete)
	* `Function` [Member](Event.SqDiscord.Session.Member)
	* `Function` [MemberEdit](Event.SqDiscord.Session.MemberEdit)
	* `Function` [MemberRemove](Event.SqDiscord.Session.MemberRemove)
	* `Function` [Channel](Event.SqDiscord.Session.Channel)
	* `Function` [ChannelEdit](Event.SqDiscord.Session.ChannelEdit)
	* `Function` [ChannelDelete](Event.SqDiscord.Session.ChannelDelete)
	* `Function` [Role](Event.SqDiscord.Session.Role)
	* `Function` [RoleEdit](Event.SqDiscord.Session.RoleEdit)
	* `Function` [RoleDelete](Event.SqDiscord.Session.RoleDelete)
	* `Function` [UserEdit](Event.SqDiscord.Session.UserEdit)

---

## Example Code (with internal cache enabled)
* [Discord Session](ExampleCode.1)

---

## Example Code (with internal cache disabled)
* [Discord Session](ExampleCode.2.1)
* [Cache Code](ExampleCode.2.2)