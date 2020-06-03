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
		
		session.Bind(SqDiscordEvent.Guild, this, onGuild);
		session.Bind(SqDiscordEvent.GuildEdit, this, onGuildEdit);
		session.Bind(SqDiscordEvent.GuildDelete, this, onGuildDelete);
		
		session.Bind(SqDiscordEvent.Channel, this, onChannel);
		session.Bind(SqDiscordEvent.ChannelEdit, this, onChannelEdit);
		session.Bind(SqDiscordEvent.ChannelDelete, this, onChannelDelete);
		
		session.Bind(SqDiscordEvent.Member, this, onMember);
		session.Bind(SqDiscordEvent.MemberEdit, this, onMemberEdit);
		session.Bind(SqDiscordEvent.MemberRemove, this, onMemberRemove);
		
		session.Bind(SqDiscordEvent.Role, this, onRole);
		session.Bind(SqDiscordEvent.RoleEdit, this, onRoleEdit);
		session.Bind(SqDiscordEvent.RoleDelete, this, onRoleDelete);
		
		session.Bind(SqDiscordEvent.UserEdit, this, onUserEdit);
		
		session.Bind(SqDiscordEvent.Disconnect, this, onDisconnect);
		session.Bind(SqDiscordEvent.Quit, this, onQuit);
		
		session.InternalCacheEnabled = false;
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
			local server = s_Servers.rawget(serverID);
			
			if(server != null) {
				if(server.Members.rawin(message.Author.ID)) {
					local member = server.Members.rawget(message.Author.ID);
					
					foreach(role in member.Roles) {
						local roleInfo = server.Roles[role];
						
						SqLog.Dbg("%s - %d", roleInfo.Name, roleInfo.Position);
					}
				}
			}
		}
	}
	
	function onGuild(guild) {
		SqLog.Inf("OnGuild");
		
		s_Servers.rawset(guild.ID, CDiscordGuild(guild));
	}
	
	function onGuildEdit(guild) {
		SqLog.Inf("OnGuildEdit");
		
		s_Servers.rawset(guild.ID, CDiscordGuild(guild));
	}
	
	function onGuildDelete(guild) {
		SqLog.Inf("OnGuildDelete");
		
		s_Servers.rawdelete(guild.ID);
	}
	
	function onChannel(channel) {
		SqLog.Inf("onChannel");
		
		local serverID = channel.ServerID;
		if(serverID != null) {
			if(s_Servers.rawin(serverID)) {
				s_Servers[serverID].Channels.rawset(channel.ID, CDiscordChannel(channel));
			}
		}
		
		s_OtherChannels.rawset(channel.ID, CDiscordChannel(channel));
	}
	
	function onChannelEdit(channel) {
		SqLog.Inf("onChannelEdit");
		
		local serverID = channel.ServerID;
		if(serverID != null) {
			if(s_Servers.rawin(serverID)) {
				s_Servers[serverID].Channels.rawset(channel.ID, CDiscordChannel(channel));
			}
		}
		
		s_OtherChannels.rawset(channel.ID, CDiscordChannel(channel));
	}
	
	function onChannelDelete(channel) {
		SqLog.Inf("onChannelDelete");
		
		local serverID = channel.ServerID;
		if(serverID != null) {
			if(s_Servers.rawin(serverID)) {
				s_Servers[serverID].Channels.rawdelete(channel.ID);
			}
		}
		
		s_OtherChannels.rawdelete(channel.ID);
	}
	
	function onMember(serverID, member) {
		SqLog.Inf("onMember");
		
		if(s_Servers.rawin(serverID)) {
			s_Servers[serverID].Members.rawset(member.ID, CDiscordMember(member));
		}
		
	}
	
	function onMemberEdit(serverID, user, roles, nick) {
		SqLog.Inf("onMemberEdit");
		
		if(s_Servers.rawin(serverID)) {
			local server = s_Servers[serverID];
			
			if(server.Members.rawin(user.ID)) {
				local member = server.Members.rawget(user.ID);
				member.User = CDiscordUser(user);
				member.Roles = roles;
				member.Nick = nick;
			}
		}
	}
	
	function onMemberRemove(serverID, user) {
		SqLog.Inf("onMemberRemove");
		
		if(s_Servers.rawin(serverID)) {
			s_Servers[serverID].Members.rawdelete(member.ID);
		}
	}
	
	function onRole(serverID, role) {
		SqLog.Inf("onRole");
		
		if(s_Servers.rawin(serverID)) {
			s_Servers[serverID].Roles.rawset(role.ID, CDiscordRole(role));
		}
	}
	
	function onRoleEdit(serverID, role) {
		SqLog.Inf("onRoleEdit");
		
		if(s_Servers.rawin(serverID)) {
			s_Servers[serverID].Roles.rawset(role.ID, CDiscordRole(role));
		}
	}
	
	function onRoleDelete(serverID, roleID) {
		SqLog.Inf("onRoleDelete");
		
		if(s_Servers.rawin(serverID)) {
			s_Servers[serverID].Roles.rawdelete(roleID);
		}
	}
	
	function onUserEdit(user) {
		SqLog.Inf("onUserEdit");
		
		foreach(server in s_Servers) {
			if(server.Members.rawin(user.ID)) {
				server.Members[user.ID].User = CDiscordUser(user);
				break;
			}
		}
		
		foreach(channel in s_OtherChannels) {
			if(channel.Recipients.rawin(user.ID)) {
				channel.Recipients[user.ID] = CDiscordUser(user);
				break;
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
myDiscord.Connect("token here");```