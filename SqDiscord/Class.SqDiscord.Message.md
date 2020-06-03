# Description

Used to represent a Discord Message.

----

## Aliases:

* `class` SqDiscord.Message

## Member Properties

* `string` [ID]()
* `integer` [Type]() *Constants available here [`SqDiscordMsgType`](Enum.SqDiscordMsgType)*
* `string` [ServerID]() *May return `null` if it is a non-guild message*
* `string` [ChannelID]()
* [`SqDiscord.User`](Class.SqDiscord.User) [Author]() *May return `null`*
* [`SqDiscord.ServerMember`](Class.SqDiscord.ServerMember) [Member]() *May return `null`*
* `string` [Content]()
* `string` [Timestamp]()
* `bool` [IsTTS]()
* `bool` [MentionEveryone]()
* `integer` [UserMentionCount]()
* `array` [UserMentions]()
* `integer` [RoleMentionCount]()
* `array` [RoleMentions]()
