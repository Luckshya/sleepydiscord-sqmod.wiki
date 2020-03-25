# Example code for squirrel script
```squirrel
class MyDiscord
{
	// To hold the raw session
	session = null;
	
	function constructor()
	{
		// Initialize the session
		session = SqDiscord.Session();
		
		// Bind our events
		session.Bind(SqDiscordEvent.Ready, this, onReady);
    		session.Bind(SqDiscordEvent.Message, this, onMessage);
	}
	
	function Connect(token)
	{
		session.Connect(token);
	}
	
	function sendMessage(channelID, message)
	{
		session.Message(channelID, message);
	}
	
	function sendEmbed(channelID, embed)
	{
		session.MessageEmbed(channelID, embed);
	}
	
	// Event onReady (Very first event for doing discord related stuff)
	function onReady()
	{
		::SqLog.Inf("Discord bot connection established successfully.");
		session.Message("channel ID", "message string"); //used to send a message to the specified channel
		
		local embed = ::SqDiscord.Embed.Embed();
		embed.SetTitle("title here");
		embed.SetDescription("description here");
		
		local field = ::SqDiscord.Embed.EmbedField();
		field.SetName("field #1");
		field.SetValue("value");

		embed.AddField(field);
		sendEmbed("channel ID", embed);
		
		sendMessage("channel ID", "message here");
	}
	
	// Event onMessage is called when a message is recieved to an acessible channel to bot
	function onMessage(channelID, author, authorNick, authorID, roles, message)
	{
		::SqLog.Inf("Channel ID: " + channelID);
		::SqLog.Inf("Author: " + author);
		::SqLog.Inf("Author Nick: " + authorNick);
		::SqLog.Inf("Author ID: " + authorID);
		::SqLog.Inf("Message: " + message);
		
		foreach(role in roles) {
			::SqLog.Inf("Role: " + role);
			::SqLog.Inf("Role Name: " + session.GetRoleName("server ID", role));
		}
	}
}

local myDiscord = MyDiscord();
myDiscord.Connect("token");```