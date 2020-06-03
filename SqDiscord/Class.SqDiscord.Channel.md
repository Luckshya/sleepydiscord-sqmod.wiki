# Description

Used to represent a Discord Channel.

----

## Aliases:

* `class` SqDiscord.Guild

## Member Properties

* `string` [ID]()
* `integer` [Type]() *Constants available here [`SqDiscordChanType`](Enum.SqDiscordChanType)*
* `string` [ServerID]() *May return `null` if it is a non-guild channel*
* `int` [Position]()
* `string` [Name]()
* `string` [Topic]()
* `bool` [IsNSFW]()
* `int` [RecipientCount]()
* `array` [RecipientsArray]() *An array containing instances of [`SqDiscord.User`](Class.SqDiscord.User)*
* `table` [RecipientsTable]() *A table containing instances of [`SqDiscord.User`](Class.SqDiscord.User)*
* `string` [OwnerID]()
* `string` [ParentID]()
