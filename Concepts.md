# Konquest Core Concepts
This plugin is focused on teams of players claiming territory and fighting other teams for control over all territory. In order to implement and expand on this core concept, Konquest provides many mechanics to survival Minecraft gameplay:
* **Kingdoms** are global teams which players may join. Kingdoms own land claimed by their members in the world. They are fixed teams created by admins.
* **Capitals** are protected claimed land areas. Each kingdom has its own capital, which acts as a safe spawn area for the kingdom members. Capitals are defined by admins and can prevent enemies from entering or damaging kingdom members.
* **Monument Templates** are special structures created by admins per-kingdom. These structures have specific requirements and must be built for each kingdom. They contain critical blocks (obsidian by default) and may contain chests. The specific layout/design of a Monument Template is up to the creativity of admins.
* **Favor** is the currency of Konquest. Favor is used to perform various actions within Konquest, but the plugin offers no method for earning Favor. That is left up to server admins using their choice of economy plugin.
* **Towns** are the main focus of claimed territory. Kingdom members may settle (create) multiple towns for a cost in favor. Towns are composed of a group of claimed land chunks. Players can claim more land to grow the size of a town. Towns include many other features, but the key concept for towns is that in their central land chunk is a monument.
* **Monuments** are structures within every town that are copied from their kingdom's monument template when the town is settled. Monuments cannot be edited by their kingdom members. They contain critical blocks (obsidian by default), that when broken by enemy kingdom players, result in the capture of the town. Upon town capture, the monument is replaced with the monument template from the attacker's kingdom, and the town territory transfers ownership.
* **Barbarians** are players that belong to no kingdom. By default, new players are barbarians before they join a kingdom. Barbarians cannot settle towns or claim land. They can however place beds in order to create a personal camp that offers chest protection. When a barbarian destroys the critical blocks of a town monument, the town is destroyed and erased from the world.

![concept overview](https://github.com/Rumsfield/konquest-doc/blob/main/img/concepts_overview.png)

## Gameplay Concepts
The intended gameplay of Konquest is for players to join a kingdom when they first join the server. Once joined as a kingdom member, players settle a town, build a base, and gear up. From this point, players can seek out enemy towns to raid and capture, or settle more towns in the unclaimed wild. This comes back to the main core concept of controlling the most territory. Players and kingdoms have a score based on towns and land.

### Joining a Kingdom
New players start out assigned to the default kingdom, Barbarians. They may choose to join an available kingdom by using the **/k join** command, which will place them into the smallest kingdom. Note, the smallest kingdom receives a percentage EXP boost (`core.kingdoms.smallest_exp_boost_percent`). If the player has a preference, **/k join (name)** will place the player into the desired kingdom, provided it does not already have too many players (`core.kingdoms.max_player_diff`). The **/k list kingdoms** command will display all kingdom names. When a player joins a kingdom, they may only switch kingdoms by first exiling themselves as a Barbarian with **/k exile**. Alternatively, joining a kingdom can be a permanent assignment (`core.kingdoms.allow_exile_switch`). Admins, however, have the ability to change a player’s kingdom with **/k admin forcejoin**. Joining a Kingdom teleports the player to that Kingdom’s capital, and displays the Tutorial Quest Book, as shown below.

Tutorial Quests, or directives, are an introductory guide to the major gameplay aspects of Konquest. There are 9 quests which players may complete for favor rewards. Each page of the book is a different quest. Players may view the Tutorial Quest Book at any time with the **/k quest** command. These quests may be disabled in the configuration (`core.directive_quests`). Players must have the appropriate `konquest.directive.*` permissions to have access to each directive/quest.

![directives](https://github.com/Rumsfield/konquest-doc/blob/main/img/tutorial_quest_diagram.png)

### Settling a Town
Any player which is not a Barbarian may settle a new town with the **/k settle (name)** command. New towns must be settled far enough away from other towns and kingdom capitals. There are several criteria for successfully settling:
* The land chunk must be flat with no more than 3 blocks of height difference at the top of the chunk
* Cannot be too close to another territory, friendly or enemy (`core.towns.min_distance_town`, `core.towns.min_distance_capital`)
* The land cannot be too high or too low in the world (`core.towns.min_settle_height`, `core.towns.max_settle_height`)
* The player must have enough favor to settle (`core.favor.cost_settle`, `core.favor.cost_settle_increment`)

A new town will spawn a copy of the kingdom’s Monument Template in the center, and claim a small area of chunks around it (`core.towns.init_radius`). The more towns a player settles or is lord of, the higher the cost will be for the next settlement (`core.favor.cost_settle_increment`). Players cannot remove towns, nor move the town monument once it's been placed.

_Example chunk grid showing a Town with 9 claimed chunks (green) and monument in the center (M). Acceptable new claims shown in yellow._
![town chunks](https://github.com/Rumsfield/konquest-doc/blob/main/img/konquest_chunks.png)

The player that settles a new town becomes the town lord. Towns have a resident list of players who are allowed to modify blocks and access containers within town land. The town lord can promote some residents to knights, who are then able to add/kick other residents to/from the town. Any kingdom member can teleport to any town within their kingdom using **/k travel (town)**. This allows kingdom members to easily help defend against raids, in addition to visiting towns that grow into trading hubs or have strategic importance.

Towns and their claimed territory offer several protections:
* Prevents hostile mob spawns.
* Protects all containers from enemy players.
* Prevents enemy players from using switches, buttons, pressure plates and doors.
* Applies the Mining Fatigue potion effect to enemy players to slow their mining speed.
* Blocks all non-resident kingdom members from editing blocks or interacting with entities (e.g. animals).
Towns **DO NOT** prevent enemies from modifying blocks within claimed land. This allows enemies to mine through walls/doors and build over obstacles. However, when there are no online members of a kingdom, enemies cannot modify or capture towns (`core.kingdoms.no_enemy_edit_offline`).

### Claiming Land
The Minecraft world is divided into areas of land called chunks. A chunk is a 16x16 block area, and can be visualized by pressing F3+G in-game. These chunks are the areas of land which can be claimed as parts of towns. By default, all chunks in the world are "The Wild" and unclaimed. Any player can claim land for any town in their own kingdom. When a player is standing in an adjacent wild chunk, the **/k claim** command will add the chunk to that town’s area. Players must spend favor to claim chunks (`core.favor.cost_claim`).

_Example chunk grid showing a Town with 17 claimed chunks (green) and monument in the center (M). Acceptable new claims shown in yellow._
![Town claimed chunks](https://github.com/Rumsfield/konquest-doc/blob/main/img/konquest_chunks_2.png)

Note that the Monument is still considered the Town center, even if the claimed land does not place it at the geometric center. All town territory must be contiguous, that is no breaks in claimed chunks.

The **/k map** command will print a text map in the chat box of nearby chunk status. Gray “-” means unclaimed wilderness. Green-colored symbols are friendly claims, and red-colored symbols are enemy claims. Using **/k map far** will print a larger map. Using **/k map auto** will print a new map when the player enters a new chunk. The map also includes a proximity value in the bottom-right, which is the distance in chunks to the center of the nearest territory. If that is an enemy town, it will be colored red, and green for a friendly town, else gray. 

