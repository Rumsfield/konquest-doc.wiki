# Konquest Commands
Below are all commands and their usage for Konquest. Every command begins with /k <command>. Arguments enclosed in “[ ]” are optional; “( )” are user-provided, and no surrounding characters are literal. The bar character “|” means “OR”. Arguments are separated by spaces.

## Player Commands
### **/k**
Displays an inventory GUI with items for each available command.

### **/k border**
Toggle border particles on or off.

### **/k chat**
Switch between global and Kingdom-only chat.

### **/k claim [radius|auto] [(value)]**
Claim a chunk for the adjacent Town. Use no arguments to claim only the chunk in which the player’s standing. Use "/k claim radius (value)" to claim a region of chunks centered around the player. Use "/k claim auto" to claim chunks as you move through the wild.

### **/k exile**
Leave your Kingdom and become a Barbarian. This will remove all of your Favor & stats and spawn you in a random wild location. You may rejoin your Kingdom or switch to another, depending on configuration settings.

### **/k favor**
Display your current amount of Favor. Also displays the various costs of Konquest commands.

### **/k fly**
Enables flight when in friendly territory.

### **/k guild [menu|create|add|kick|rename] [name]**
Manage a guild.
* **/k guild** or **/k guild menu**: Opens the guild management menu.
* **/k guild create (name)**: Create a new guild.
* **/k guild add (name)**: Invites a player to join your guild.
* **/k guild kick (name)**: Removes a player from your guild.
* **/k guild rename (name)**: Changes the name of your guild.

### **/k help**
Prints all commands, arguments and descriptions into chat.

### **/k info [(kingdom)|(town)|(player)]**
Display info about different things. Use no argument for info on your own Kingdom. Else provide the name of a Kingdom, Town or player.

### **/k join [(kingdom)|(town)]**
Join a Kingdom. Use no argument to join the smallest Kingdom. Optionally provide the Kingdom name you wish to join. When the player is a Kingdom member, joins the given Town.

### **/k leave (town)**
When the player is a Kingdom member, leave the given Town.

### **/k list kingdoms|towns**
List all Kingdoms or Towns in the player’s Kingdom.

### **/k map [far|auto]**
Display a map in chat of chunks surrounding the player. Use no arguments to display a map of 9x9 chunks. Use "/k map far" to display a map of 19x19 chunks. Use "/k map auto" to display a 9x9 map every time you enter a new chunk (toggle on/off).

### **/k prefix**
Apply prefix titles to the in-chat player name, unlocked from different stat levels. Opens a GUI menu to select from unlocked prefix titles, or choose to disable your prefix.

### **/k quest**
Display the tutorial quest log book.

### **/k score [(player)|all]**
Displays an inventory GUI with pages detailing the player's Kingdom score, player score, stats and Kingdom leaderboard. Use no arguments to display the score menu for yourself. Use "/k score all" to print a summary of all Kingdom scores in chat.

### **/k settle (name)**
Settle a new Town with the given name. Spawns the Kingdom Monument in the chunk where the player is located.

### **/k spy**
Generate an unexplored map centered on the nearest enemy Town. This may cost Favor.

### **/k stats**
Display the player's own stats book. The pages detail each stat and stat category, with unlocked prefix titles and progression towards the next title to unlock.

### **/k town (town) options|plots|add|kick|knight|lord|rename|upgrade|shield [(name)]**
Manages towns which the player has access to.
* **/k town (town) options**: Open the town options menu. (Lord only)
  * Open - Make a Town open, where any Kingdom member may join by using "/k join (town)".
  * Plot - Allow residents to only build within plots.
  * Redstone - Allow enemies to use redstone switches and doors within the town.
* **/k town (town) plots**: Open the town plots menu. (Lord, Knights)
* **/k town (town) add (player)**: Add a Kingdom member as a Resident to the Town. The other player must also use the "/k join (town)" command. (Lord, Knight)
* **/k town (town) kick (player)**: Kick a Resident from the Town. (Lord, Knight)
* **/k town (town) knight (player)**: Promote a Resident to be a Knight. (Lord only)
* **/k town (town) lord (player)**: Transfer Lordship to another Kingdom member. Can be used to claim Lordship if a Town is partially or fully abandoned. (Lord only if there is a Lord, else Knight only if there are any Knights, else Residents only if there are any Residents, else any Kingdom member)
* **/k town (town) rename (name)**: Changes the name of the Town. (Lord only)
* **/k town (town) upgrade**: Displays an inventory GUI of available Town Upgrades to purchase.
* **/k town (town) shield**: Displays an inventory GUI of available Town Shields and Town Armors to purchase.


### **/k travel (town)|capital|camp|wild**
Teleport to the given Town, or to your Kingdom’s capital, or to your Barbarian Camp, or to a random Wild location near the center of the world.

### **/k unclaim [radius|auto] [(value)]**
Unclaim a chunk for the current Town. Use no arguments to unclaim only the chunk in which the player’s standing. Use "/k unclaim radius (value)" to unclaim a region of chunks centered around the player. Use "/k unclaim auto" to unclaim chunks as you move through the town. Only town lords can use this command on their own towns.

## Admin Commands
### **/k admin bypass**
Toggle admin bypass mode on/off, which allows the player to ignore certain plugin protections like block edits in capital territory.

### **/k admin claim [radius|auto|undo] [(value)]**
Claim a chunk for the adjacent Town or Capital. Ignores Favor checks. Use no arguments to claim only the chunk in which the player’s standing. Use "/k admin claim radius (value)" to claim a region of chunks centered around the player. Use "/k admin claim auto" to claim chunks as you move through the wild. Use "/k admin claim undo" to remove the claimed land for the previous claim command, up to 10 times.

### **/k admin flag (flag) (value)**
Sets the given Kingdom flag to the specified value. Use no arguments to list available flags.

### **/k admin forcecapture (town) (kingdom)**
Force the given town to become captured by the given kingdom, transferring ownership and replacing the town monument.

### **/k admin forceexile (player) [full]**
Force a player into exile and turn them into a Barbarian. Use the “full” argument to revert a player back to as if they are a new player to the server.

### **/k admin forcejoin (player) (kingdom)**
Force a player to join the given Kingdom name. They will be teleported to the new Kingdom's capital travel point.

### **/k admin forcetown (town) options|plots|add|kick|lord|knight|rename|upgrade|shield|armor [(arg1)] [(arg2)]**
Force a Town to accept the given management properties, similar to /k town. When using the "upgrade" sub-command, specify the upgrade name and level as arguments.

### **/k admin forceguild (guild) [menu|add|kick|rename] [name]**
Manage any guild.
* **/k admin forceguild (guild)** or **/k admin forceguild (guild) menu**: Opens a guild management menu.
* **/k admin forceguild add (name)**: Invites a player to join the guild.
* **/k admin forceguild kick (name)**: Removes a player from the guild.
* **/k admin forceguild rename (name)**: Changes the name of the guild.

### **/k admin help**
Displays a list of all admin commands with descriptions in the chat box.

### **/k admin list kingdoms|towns|all**
List all Kingdoms, all Towns, or every Town for each Kingdom (all).

### **/k admin makekingdom (kingdom)**
Create a new Kingdom with the given name. Claims the chunk where the player is located as the new Kingdom's capital territory.

### **/k admin maketown (town) (kingdom)**
Create a new Town with the given name for the given Kingdom. Ignores Favor checks.

### **/k admin monument (kingdom) create|remove|show**
Create, remove or show a Monument Template for the given Kingdom name. See (PAGE TBD) on the rules for creating a Monument Template. Using the "show" sub-command will outline the existing Monument Template in green particles for a limited duration of time.

### **/k admin reload**
Reloads plugin configuration files and updates the plugin with their current settings.

### **/k admin removekingdom (kingdom)**
Delete a Kingdom with the given name. Removes that Kingdom's capital territory and Towns.

### **/k admin removetown (kingdom) (town)**
Delete from the given Kingdom the specified Town name.

### **/k admin rename (kingdom) (oldName) (newName)**
Update the name of a Kingdom or Town for the given Kingdom. To change a Kingdom name, use "/k admin rename (kingdom) (kingdom) (newName)". To change a Town name, use "/k admin rename (kingdom) (town) (newName)".

### **/k admin ruin create|remove|criticals|spawns [(name)]**
Manage Ruin territories in any world. Create or remove Ruins by name, or set the Critical and Spawn block locations within a specific Ruin.

### **/k admin save**
Save all Kingdom and player data to file.

### **/k admin settravel**
Set the travel teleport location for the currently occupied territory to the player’s current location.

### **/k admin stat (player) (stat) show|set|add|clear [(value)]**
Manage an individual player's stats. Specify a player name and stat name, and then either show its current value, set it to a new value, add onto its current value, or clear it to 0.

### **/k admin travel (kingdom)|(town)|(camp)**
Teleport to the given Town or Kingdom Capital. Ignores Favor cost and allows travel to enemy Towns. May require admin bypass mode to be active in order to travel to enemy Capitals.

### **/k admin unclaim**
Turn the player’s current chunk back into the wild.
