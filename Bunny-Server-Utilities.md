## Modules
*  JPM - Just Private Messages 
*  Home
*  back
*  spawn  
*  tpcost  - Teleport Cost
*  GRTP - Group Teleport  
*  Join Announce
*  Rising Sun  
*  Bunny Bell  
*  Remove Deny  
*  cooldown  
*  SSM - Simple Server Messages  
*  Warn  
***
  
## Commands
### /bsu, /bunnyserverutility, /bunnyserverutilities
* /bsu help - Displays help information about the entire mod  
* /bunnyserverutility help - Displays help information about the entire mod  
* /bunnyserverutilities help - Displays help information about the entire mod
* /bsu version - Displays version information for Bunny's Server Utilities  
* /bunnyserverutility version - Displays version information for Bunny's Server Utilities  
* /bunnyserverutilities version - Displays version information for Bunny's Server Utilities  
***
  
### /sethome, /home
Allows the player to set a home point. By default, only one home point is allowed. The admin can increase the number of homes the players can save. 
*  /sethome - sets your current location as your home point for the /home command  
*  /sethome enable - Enables the /sethome module  
*  /sethome disable - Disables the /sethome module  
*  /sethome costitem [ItemName] - Set the item that will be consumed to set a home if /tpcosts is enabled (Format: game:stick)  
*  /sethome costqty [Number] - set the number of items that will be consumed to set a home if /tpcosts is enabled  
*  /sethome help - Displays help information for the /sethome command  
*   
*  /home - Teleports the user to their home location, set with /sethome  
*  /home enable - Enables the /home module  
*  /home disable - Disables the /home module  
*  /home costitem [ItemName] - Set the item that will be consumed to teleport to home IF /tpcosts is enabled (Format: game:stick)    
*  /home costqty [Number] - set the number of items that will be consumed to teleport to home IF /tpcosts is enabled  
*  /home help - Displays help information for the /home command  
*  /home limit [Number] - Sets a limit of [Number] homes that can be set. 
*  /home delete [Number] - removes the home corresponding to the number entered  
***
  
### /back
A back point is saved each time the player teleports with BSU or dies. you can then use the back command to return to that point. 
*  /back - teleports the player to the location they last used a teleport from BSU or died  
*  /back enable - Enables the /back module  
*  /back disable - Disables the /back module  
*  /back costitem [ItemName]- Set the item that will be consumed to use /back IF /tpcosts is enabled (Format: game:stick)  
*  /back costqty [Number] - set the number of items that will be consumed to use /back IF /tpcosts is enabled  
*  /back help - Displays help information for the /back command  
*  /back playercooldown [Number] - Sets the cooldown timer for players to [Number] in minutes 
***
  
### /spawn
Allows the player to teleport to the spawn point set with /setspawn  
*  /spawn - Teleports the player to the spawn point  
*  /spawn enable - Enables the /spawn command  
*  /spawn disable - disables the /spawn command  
*  /spawn help - Displays in-game help for the /spawn command  
*  /spawn playercooldown [Number] - Sets the time in minutes players must wait between /spawn attempts  
*  /spawn costitem [ItemName] - Set the item that will be consumed to teleport to spawn IF /tpcosts is enabled (Format: game:stick)    
*  /spawn costqty [Number] - set the number of items that will be consumed to teleport to spawn IF /tpcosts is enabled  
***
  
### /tpcost
Allows the admin to set teleport costs for each teleport  
*  /tpcost enable - When this is enabled you can set costitem and costqty for teleports  
*  /tpcost disable - disables costs for all teleports  
*  /tpcost help - Displays in-game help for /tpcost commands  
***
  
### /grtp - Group Teleport
At a configurable interval, a new teleport point will be generated within a set radius. An admin can change the radius and the cooldown.  
*  /grtp - Teleports the player to a point that changes every set period of time  
*  /grtp radius [Number] - set the radius from world center that the teleport point could be set  
*  /grtp cooldown [Number] - Sets the amount of time in minutes before a new GRTP point is generated
*  /grtp now - Sets the GRTP point to move as soon as possible
*  /grtp enable - Enables the /grtp module  
*  /grtp disable - Disables the /grtp module  
*  /grtp costitem [ItemName] - Set the item that will be consumed to use grtp IF /tpcosts is enabled (Format: game:stick)  
*  /grtp costqty [Number] - set the number of items that will be consumed to use grtp IF /tpcosts is enabled  
*  /grtp playercooldown [Number] - Sets the time in minutes players must wait between /grtp attempts  
*  /grtp help - Displays help information for the /grtp command  
***
  
### /joinannounce
When enabled, the server will send a message informing the players that a new player has joined for the first time.  
* /joinannounce enable - When this is enabled the server will receive a broadcast message each time a new user joins the server for the first time.  
* /joinannounce disable - disables the join announce module  
* /joinannounce help - Displays in-game help for /joinannounce  
***
  
### /rs - Bunny's Rising Sun
Bunny's Rising Sun will advance the time to the set "Dawn" point if a new player logs into the server for the first time after the "Dusk" point. 
*  /rs dawn - Sets the time that Rising Sun will advance the time to  
*  /rs dusk - Sets the time that Rising Sun considers "Night time"  
*  /rs disable - disables the rising sun module  
*  /rs enable - enables the rising sun module  
*  /rs help - displays help for the rising sun module  
***
  
### /bb  - Bunny Bell
When enabled, a player will hear a "ding" when their name is typed into chat  
*  /bb help - Displays help information for Bunny Bell  
*  /bb disable - Disables the Bunny Bell module  
*  /bb enable - Enables the Bunny Bell module  
***
  
### /removedeny  
This command will remove a denial from the vanilla priviledge system. Currently they are un-reversable without mods, so this command will let you remove that denial through BSU.
*  /removedeny [playername] [Priviledge] - Removes a privilege denial from the player  
***
  
### /cooldown - List cooldowns for all teleports  
If you have a teleport cooldown active, this will list them all
*  /cooldown - Displays a list of all your cooldowns  
***
  
### /ssm  - Simple Server Messages
This module broadcasts custom messages to the server.
*  /ssm add [Enter Message Here] - adds the entered message to the boradcast list
*  /ssm remove [Number] - Remove the message at the numbers index
*  /ssm list - Lists all the current messages
*  /frequecy [number] - set the how many minutes between each server message
***
 
### /warn  
This module allows an admin to log a player in a warning list to view player information and infractions at a later date. This does not inform the player that they have been warned.
*  /warn list - Displays a list of the players with warnings
*  /warn list [playername] - Displays a list of the player's warnings  
*  /warn [playername] [reason] - logs a warning for the player with a written reason  
***
 
### /tpt, /tpaccept, /tpdeny  - Teleport To
This command allows a player to teleport to another.
*  /tpt [Playername] - Asks the target player to allow you to teleport to them  
*  /tpt help - Displays help information for the /tpt command  
*  /tpt enable - Enables the /tpt module  
*  /tpt disable - Disables the /tpt module  
*  /tpt playercooldown [Number] - Sets the cooldown time in minutes for the player to use /tpt
*  /tpt costqty [Number] - Sets the cost number if /tpcost is enabled
*  /tpt costitem [ItemName] - Sets the item cost if /tpcost is enabled (Format: game:stick)  
*  /tpt wipe - Wipes the TPT teleport waitlist. If a /tpt request is stuck, try this  
*  /tpaccept - Accepts a pending teleport request  
*  /tpdeny - denies a pending teleport request
***
 
### /rtp  - Random Teleport
This command will teleport a player to a random location
*  /rtp - Teleports the player to a point that changes every set period of time  
*  /rtp radius [Number] - set the radius from world center that the teleport point could be set  
*  /rtp cooldown [Number] - Sets the time in minutes players must wait between /rtp attempts  
*  /rtp now - Sets the GRTP point to move as soon as possible
*  /rtp enable - Enables the /rtp module  
*  /rtp disable - Disables the /rtp module  
*  /rtp costitem [ItemName] - Set the item that will be consumed to use rtp IF /tpcosts is enabled (Format: game:stick)  
*  /rtp costqty [Number] - set the number of items that will be consumed to use rtp IF /tpcosts is enabled  
*  /rtp playercooldown [Number] - Sets the time in minutes players must wait between /rtp attempts  
*  /rtp help - Displays help information for the /grtp command  
***
 
### /ironman  
Disables teleports, drops all items, and teleports the player into the deep wilderness.
*  /ironman enable - Allows players to use the /ironman command  
*  /ironman disable - Disables the Ironman module  
*  /ironman highscores - displays the highscores of ironman players  
*  /ironman confirm - after using /ironman you must confirm before teleportation  
*  /ironman - After confirmation you will be teleported with none of your items to a random location. All teleports will be disabled.  
*  /ironman help - Displays help for the ironman module  
***
 
### /jpm, /dm, /reply, /r Just Private Message
Allows the players to send private messages.
*  /jpm help - Displays help for the JPM module  
*  /jpm enable - Enables the private message module  
*  /jpm disable - disables the private message module  
*  /dm [Playername] [Message] - sends a private message to the target player.  
*  /r - Replies to the last person to message you.  
*  /reply - Replies to the last person to message you.  
***
 
## Privileges
using these privileges you can set granular permissions for your players.  
Grant a privilege: /player [playername] privilege grant [privilegeName]  
Remove a privilege: /player [playername] privilege revoke [privilegeName]  
* home - grants the ability to use home teleport  
* back - grants the ability to use back teleport  
* grtp - grants the ability to use grtp teleport  
* ssm - grants the ability to add/remove messages to the simple server messages list  
* warn - grants the ability to add to and view the warned players list  
* tpt - grants the ability to request to teleport to a player  
* rtp - grants the ability to use the random teleport  
* ironman - grants the ability to use the ironman module  
* jpmadmin - Allows the user to perform admin jpm commands and see chats  
* pm - grants the ability to send private messages  
