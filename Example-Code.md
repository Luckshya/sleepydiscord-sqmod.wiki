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
		session.Bind(SqDiscordEvent.Error, this, onError);
		session.Bind(SqDiscordEvent.Disconnect, this, onDisconnect);
		session.Bind(SqDiscordEvent.Quit, this, onQuit);
		
		// If you turn it ON, make sure you log errors in onError event as no errors will be logged by default until this is enabled
		// If you keep it disabled, the errors will be logged as usual as it used to before
		session.ErrorEventEnabled = true;
	}
	
	function Connect(token)
	{
		session.Connect(token);
	}
	
	function sendMessage(channelID, message)
	{
		session.Message(channelID, message);
	}
	
	function sendEmbed(channelID, content, embed)
	{
		session.MessageEmbed(channelID, content, embed);
	}
	
	// Event onReady (Very first event for doing discord related stuff)
	function onReady()
	{
		::SqLog.Inf("Discord bot connection established successfully.");
		
		local embed = ::SqDiscord.Embed.Embed();
		embed.SetTitle("title here");
		embed.SetDescription("description here");
		
		local field = ::SqDiscord.Embed.EmbedField();
		field.SetName("field #1");
		field.SetValue("value");

		embed.AddField(field);
		sendEmbed("channel ID", "content here", embed);
		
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

	function onError(code, message) {
		// Log the error
		// Can also be used to skip some errors like Error 429 and Error 5005
		// that spams the console which are not really important to log
		// But make sure you log all other errors as it can be used to debug incase anything bugs out
		SqLog.Err("%d - %s", code, message);
	}
	
	function onDisconnect() {
		SqLog.Inf("Discord session has disconnected.");
	}
	
	function onQuit() {
		SqLog.Inf("Discord session has quit.")
	}
}

myDiscord <- MyDiscord();
myDiscord.Connect("token");