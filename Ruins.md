# Ruins Setup
This page explains how to set up ruin territories on your server. A ruin is like a town, but it does not have a monument and does not belong to any kingdom. Ruins have the following properties:
* Composed of claimed land chunks, which appear as gray/white on the map.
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
6. Set spawn blocks.

### 1 Find a Location
blurb

### 2 Create a Ruin
blurb

### 3 Claim Land
blurb

### 4 Build Structures
blurb

### 5 Set Critical Blocks
blurb

### 6 Set Spawn Blocks
blurb