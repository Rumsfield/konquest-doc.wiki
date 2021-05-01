# Ruins Setup
This page explains how to set up ruin territories on your server. A ruin is like a town, but it does not have a monument and does not belong to any kingdom. Ruins have the following properties:
* Composed of claimed land chunks, which appear as gray/white on the map.
* No player can edit blocks within ruin territory.
* Contain any number of critical blocks, located anywhere within the ruin territory.
* Contain any number of spawn blocks, which act as the spawn points for Ruin Golems, located anywhere within the ruin territory.
* Spawn Ruin Golems for each spawn block when a player enters the ruin.
* Target all Ruin Golems to players who interact with a critical block.
* Give a favor and experience reward to all players inside the ruin when the last critical block is destroyed.

## Ruin Golems
Ruin Golems are Iron Golem entities which have been modified by the Konquest plugin. They have the following characteristics:
* 4x the max health of a normal Iron Golem.
* 1.5x the starting health of a normal Iron Golem. This makes the golem appear damaged, while still having more health than a typical Iron Golem.
* 1.5x faster than a normal Iron Golem.
* Makes noise when targeting a player.
* Respawns upon death after some duration (`core.ruins.respawn_cooldown`).
* Targets players who interact with critical blocks.
* Stops targeting players who leave the ruin territory.
* Consumes other monsters in close proximity.

## Configuration
The properties of ruins can be configured in the core.yml config file. See the [Configuration](https://github.com/Rumsfield/konquest-doc/wiki/Configuration#coreyml) page, in core.yml section core.ruins.*.

## How to Set Up
Managing ruins is done entirely through the **/k admin ruin** command. You can create ruins in any world on the server, including The End and Nether. The overall steps to creating a ruin are as follows:
1. Go to a location where you want the ruin to be placed.
2. Create the ruin with the command.
3. Claim land for the ruin.
4. Build structures within the ruin.
5. Set critical blocks.
6. Set spawn blocks (optional).

### 1 Find a Location
* Go to a location to place the ruin. This can be in any world. Your player location will be the center of the new ruin.

### 2 Create a Ruin
* Use command **/k admin ruin create (name)** to create the new ruin and claim the chunk you're standing in for its territory.
* To remove a ruin, use command **/k admin ruin remove (name)**.
* To view a list of all ruins, use command **/k admin list ruins**.
* To teleport to ruins, use command **/k admin travel (name)**.

### 3 Claim Land
* Claim land for the new ruin as you see fit, using **/k admin claim** and its sub-commands.
* Remember than no player can edit blocks within the ruin territory.
* Also remember that ruin golems will spawn when players enter the territory.

### 4 Build Structures
* Enable **/k admin bypass** as necessary to build within ruin land.
* Build whatever structures you want within the ruin.
* Place any number of critical blocks (`core.ruins.critical_block`) anywhere inside of the ruin land. Players must destroy all of them for a reward.

### 5 Set Critical Blocks
* Once all of the critical blocks are placed, use command **/k admin ruin criticals (name)**.
* Click on every critical block within the ruin.
* Click in the air when you are finished.
* If you wish to re-set the critical blocks, use the same command again and click on the blocks you want.

### 6 Set Spawn Blocks (optional)
* You may optionally set spawn locations for Ruin Golems within the ruin. Each spawn location you set will spawn a Ruin Golem. The more spawn locations, the more difficult it may be for players to fight through the ruin.
  * 1 - 2 Ruin Golem is a good match for a single attacking player.
  * 3 - 5 Ruin Golems are a good match for a small group of attacking players.
  * 6+ Ruin Golems may present a challenge for a large group of attacking players.
* Use command **/k admin ruin spawns (name)** to begin selecting spawn locations.
* Click on each spawn location you want. The Ruin Golem will spawn on the top of the block. This can be any block.
* Click in the air when you are finished.
* If you wish to re-set the spawn blocks, use the same command again and click on the blocks you want.
* If you want to remove all spawns, use the same command again but then click in the air to cancel.