# Example code for squirrel script
```squirrel
// Table to hold our Discord CSessions
sessions <- {};

// Wrapper class to manage our session
class CDiscord	
{
	session 		= null;
	connID			= null;
		
	channels 		= null; 	
		
	function constructor()	
	{	
		session 		= ::SqDiscord.CSession();	
		connID			= session.ConnID;	
			
		channels		= { "general" : "channed ID" };	
			
		::sessions.rawset(connID, this);	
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
		
	function onReady()	
	{	
		local embed = ::SqDiscord.Embed.Embed();	
		embed.SetTitle("Title");	
		embed.SetDescription("Description");	
			
		sendEmbed(channels["general"], embed);	
	}	
		
	function onMessage(channelID, author, authorNick, authorID, roles, message)	
	{	
		print("A message is received by Discord connection at ID: " + connID);	
	}	
}	
function onDiscord_Ready(session)	
{	
	if(sessions.rawin(session.ConnID))	
	{	
		local session_s = sessions.rawget(session.ConnID);	
		session_s.onReady();	
	}	
}	
function onDiscord_Message(session, channelID, author, authorNick, authorID, roles, message)	
{	
	if(sessions.rawin(session.ConnID))	
	{	
		local session_s = sessions.rawget(session.ConnID);	
		session_s.onMessage(channelID, author, authorNick, authorID, roles, message);	
	}	
}	
local myDiscord = null;	
myDiscord = CDiscord();	
myDiscord.Connect("token");	
//Important: Please use `::` (Global scope operator) to access global variables inside `CDiscord` class.