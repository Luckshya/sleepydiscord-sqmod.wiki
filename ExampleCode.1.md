```squirrel
class MyDiscord
{
	session = null;
	s_Servers = null;
	s_OtherChannels = null;
	
	function constructor()
	{
		session = SqDiscord.Session();
		
		s_Servers = {};
		s_OtherChannels = {};
		
		session.Bind(SqDiscordEvent.Ready, this, onReady);
    		session.Bind(SqDiscordEvent.Message, this, onMessage);
		session.Bind(SqDiscordEvent.Error, this, onError);
		session.Bind(SqDiscordEvent.Disconnect, this, onDisconnect);
		session.Bind(SqDiscordEvent.Quit, this, onQuit);
		
		session.InternalCacheEnabled = true;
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
		session.MessageEmbed(channelID, "", embed);
	}
	
	function onReady() {
		SqLog.Inf("Discord bot connection established successfully.");
	}
	
	function onMessage(message) {
		SqLog.Inf("OnMessage");
		
		local serverID = message.ServerID;
		
		if(serverID != null) {
			local guild = session.GetGuild("server ID");
			if( guild != null && message.Author != null && guild.MembersTable.rawin(message.Author.ID) ) {
				local member = guild.MembersTable[message.Author.ID];
				foreach(roleID in member.Roles) {
					SqLog.Inf(session.GetRoleName("server ID", roleID));
				}
			}
		}
	}
	
	function onError(code, message) {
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
myDiscord.Connect("token here");