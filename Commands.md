# Konquest Commands
Below are all commands and their usage for Konquest. Every command begins with /k <command>. Arguments enclosed in “[ ]” are optional; “( )” are user-provided, and no surrounding characters are literal. The bar character “|” means “OR”. Arguments are separated by spaces.

## Player Commands
* **/k** - Displays an inventory GUI with items for each available command.
* **/k chat** - Switch between global and Kingdom-only chat.
* **/k claim [radius|auto] [(value)]** - Claim a chunk for the adjacent Town. Use no arguments to claim only the chunk in which the player’s standing. Use "/k claim radius <value>" to claim a region of chunks centered around the player. Use "/k claim follow" to claim chunks as you move through the wild.
* **/k exile** - Leave your Kingdom and become a Barbarian. This will remove all of your Favor & stats and spawn you in a random wild location. You may rejoin your Kingdom or switch to another, depending on configuration settings.
* **/k favor** - Display your current amount of Favor. Also displays the various costs of Konquest commands.
* **/k help** - Prints all commands, arguments and descriptions into chat.
* **/k info [(kingdom)|(town)|(player)]** - Display info about different things. Use no argument for info on your own Kingdom. Else provide the name of a Kingdom, Town or player.
* **/k join [(kingdom)|(town)]** - Join a Kingdom. Use no argument to join the smallest Kingdom. Optionally provide the Kingdom name you wish to join. When the player is a Kingdom member, joins the given Town.
* **/k leave (town)** - When the player is a Kingdom member, leave the given Town.
* **/k list kingdoms|towns** - List all Kingdoms or Towns in the player’s Kingdom.
* **/k map [far|auto]** - Display a map in chat of chunks surrounding the player. Use no arguments to display a map of 9x9 chunks. Use "/k map far" to display a map of 19x19 chunks. Use "/k map auto" to display a 9x9 map every time you enter a new chunk (toggle on/off).
* **/k prefix (name)|off** - Apply prefix titles to the in-chat player name, unlocked from different stat levels. Use "/k prefix off" to remove the prefix.
* **/k quest** - Display the tutorial quest log book.
* **/k score [(player)|all]** - Displays an inventory GUI with pages detailing the player's Kingdom score, player score, stats and Kingdom leaderboard. Use no arguments to display the score menu for yourself. Use "/k score all" to print a summary of all Kingdom scores in chat.
* **/k settle (name)** - Settle a new Town with the given name. Spawns the Kingdom Monument in the chunk where the player is located.
* **/k spy** - Generate an unexplored map centered on the nearest enemy Town. This may cost Favor.
* **/k stats** - Display the player's own stats book. The pages detail each stat and stat category, with unlocked prefix titles and progression towards the next title to unlock.
* **/k town (town) open|close|add|kick|knight|lord|rename|upgrade [(name)]** - Manages towns which the player has access to. See below for details.
* **/k travel (town)|capital|camp|wild** - Teleport to the given Town, or to your Kingdom’s capital, or to your Barbarian Camp, or to a random Wild location near the center of the world.

The "/k town" command has many sub-commands, all for the purpose of managing a Town. Town Lords may use all sub-commands. Town Knights may only use a few.
* **/k town (town) open** - Make a Town open, where any Kingdom member may join by using "/k join (town)". (Lord only)
* **/k town (town) close** - Make a Town closed, where Kingdom members can only join if they are added. (Lord only)
* **/k town (town) add (player)** - Add a Kingdom member as a Resident to the Town. The other player must also use the "/k join (town)" command. (Lord, Knight)
* **/k town (town) kick (player)** - Kick a Resident from the Town. (Lord, Knight)
* **/k town (town) knight (player)** - Promote a Resident to be a Knight. (Lord only)
* **/k town (town) lord (player)** - Transfer Lordship to another Kingdom member. Can be used to claim Lordship if a Town is partially or fully abandoned. (Lord only if there is a Lord, else Knight only if there are any Knights, else Residents only if there are any Residents, else any Kingdom member)
* **/k town (town) rename (name)** - Changes the name of the Town. (Lord only)
* **/k town (town) upgrade** - Displays an inventory GUI of available Town Upgrades to purchase.

## Admin Commands
* **/k admin bypass** - 
* **/k admin claim [radius|auto] [(radius)]** - 
* **/k admin flag (flag) (value)** - 
* **/k admin forceexile (player) [full]** - 
* **/k admin forcejoin (player) (kingdom)** - 
* **/k admin forcetown (town) open|close|add|kick|lord|knight|rename|upgrade [(arg1)] [(arg2)]** - 
* **/k admin help** - 
* **/k admin list kingdoms|towns|all** - 
* **/k admin makekingdom (kingdom)** - 
* **/k admin maketown (town) (kingdom)** - 
* **/k admin monument (kingdom) create|remove|show** - 
* **/k admin reload** - 
* **/k admin removekingdom (kingdom)** - 
* **/k admin removetown (kingdom) (town)** - 
* **/k admin rename (kingdom) (oldName) (newName)** - 
* **/k admin ruin create|remove|criticals|spawns** - 
* **/k admin save** - 
* **/k admin settravel** - 
* **/k admin stat (player) (stat) show|set|add|clear [(value)]** - 
* **/k admin travel (kingdom)|(town)** - 
* **/k admin unclaim** - 
