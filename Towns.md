This page covers all details about towns in Konquest. On this page...
1. TODO

## Overview
A Town is an area of claimed land with a Monument in the game world. Players create new towns for their kingdom with the command `/k settle (name)`. Kingdoms start with a special town, called the Capital, that has extra immunity conditions. When the capital is captured, the [kingdom is removed](https://github.com/Rumsfield/konquest-doc/wiki/Kingdoms#kingdom-conquering). When a town is captured, it changes ownership to the attacking player's kingdom, which then has access to all chests and containers within town land.

## Town Features
The main purpose of towns is to claim chunks of land in the world, which protect access to chests and containers, among other things. Players claim more land for the nearest town with the command `/k claim`. If `core.towns.allow_unclaim: true`, the town lord can unclaim chunks of land from a town with command `/k unclaim`.

### The Monument
Every kingdom uses a [monument template](https://github.com/Rumsfield/konquest-doc/wiki/Monument-Templates), which is a structure that gets copied into every new town to become the Town Monument. The chunk that contains the Monument has special features:
* Friendly kingdom members cannot break or place any blocks.
* Chests will produce random loot for the town lord and knights, periodically set by `core.monuments.loot_refresh`.
* Contains the travel point for the town, where players will teleport to by using the `/k travel` command.
* Enemy players at war with the kingdom can break blocks, but cannot place any blocks.
* When all of the critical blocks (default obsidian, `core.monuments.critical_block`) have been destroyed, the town is captured for the enemy kingdom, and the attacking player becomes the new town lord.
* When an enemy breaks blocks in the Monument and then stops attacking, the monument will automatically re-generate after some time set by `core.monuments.damage_regen`.

Monument loot chests are included in the monument template by admins. When the town lord or knights open a loot chest within the monument, random loot is added based on [this configurable table](https://github.com/Rumsfield/konquest-doc/wiki/Loot-Table). The loot chest is a game mechanic that's intended to incentivize players to settle multiple towns and claim more land for their kingdom. It can also make the survival gameplay aspect easier if the loot frequently provides materials that are slow to obtain normally, putting greater emphasis on attacking enemy towns.

### Travel
Any kingdom member, or player in an allied kingdom, can travel to a town with the `/k travel` command. This teleports the player to the travel point within the town monument. There is a setting for travel warmup time, where the player must hold still before travel or else it gets cancelled, set by `core.travel.cancel_on_move` and `core.travel.warmup`. Any kingdom member may travel to a town, but they still need to be added as a resident to build in it if the town is closed. During an attack, players that travel to a town when critical blocks are being destroyed can receive a reward in Favor, set by `core.favor.rewards.defend_raid`. **The important aspect of travel is that any kingdom member can come to any town to help defend it from attackers.**

There is a travel cooldown timer for every town, with a time specified by `core.towns.travel_cooldown`. When a player travels to a town, they cannot travel there again until the cooldown is over. This applies on a per-town basis, so while a cooldown for one town is active, the player can still travel to another town. This feature is intended to prevent players who die while defending a town from attack from respawning and traveling back too quickly.

### Open vs Closed
There is a town option to make a town either open or closed. By default, new towns are closed, which means that players must be invited to join by the town lord or knights. Alternatively, when a town is open, any kingdom member may join the town as a resident. Towns offer different protections when open and closed.

| Option | Who can build | Who can open chests | Who can kill/use animals | Who can trade with villagers |
| --- | --- | --- | --- | --- |
Open | All kingdom members | All kingdom members | All kingdom members | All kingdom, trade, allied members
Closed | Only residents | Only residents | Only residents | All kingdom, trade, allied members 

## Settling Towns

## Residency

## Management

### Options

### Upgrades

### Shields & Armor

### Town Plots

## Trade Specialization

## Properties