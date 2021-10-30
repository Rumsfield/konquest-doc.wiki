# Konquest Permissions
The plugin includes permission nodes which can be used with any permissions plugin, however there are special integrations with the LuckPerms permissions plugin. All permissions are granted to OPs by default. Normal players must be given the specific nodes you want them to have.

## Top-Level Permissions
* **konquest.***
> Gives access to all Konquest permissions
* **konquest.command.***
> Gives access to all Konquest commands
* **konquest.directive.***
> Gives access to all Konquest directives
* **konquest.compass**
> Compass points to nearest enemy town
* **konquest.join.\<kingdom\>**
> Allows players to join \<kingdom\>, when core.yml option `core.kingdoms.per_kingdom_join_permissions` is true.
> For example, to join the kingdom Rome, players would need permission "konquest.join.rome".
* **konquest.discount.\<X\>**
> Applies a X% discount to all Favor withdraws, 0 < X < 100
* **konquest.prefix.\<label\>**
> Grants access to a custom prefix, as defined by labels in prefix.yml

## Command Permissions
* **konquest.command.admin**
> Gives access to all admin commands
* **konquest.command.border**
> Gives access to border command
* **konquest.command.chat**
> Gives access to chat command
* **konquest.command.claim**
> Gives access to claim command
* **konquest.command.exile**
> Gives access to exile command
* **konquest.command.favor**
> Gives access to favor command
* **konquest.command.fly**
> Gives access to fly command
* **konquest.command.help**
> Gives access to help command
* **konquest.command.info**
> Gives access to info command
* **konquest.command.join**
> Gives access to join command
* **konquest.command.leave**
> Gives access to leave command
* **konquest.command.list**
> Gives access to list command
* **konquest.command.map**
> Gives access to map command
* **konquest.command.prefix**
> Gives access to prefix command
* **konquest.command.quest**
> Gives access to quest command
* **konquest.command.score**
> Gives access to score command
* **konquest.command.settle**
> Gives access to settle command
* **konquest.command.spy**
> Gives access to spy command
* **konquest.command.stats**
> Gives access to stats command
* **konquest.command.town**
> Gives access to town command
* **konquest.command.travel**
> Gives access to travel command

## Directive Permissions
* **konquest.directive.attack**
> Receive a reward for attacking an enemy town, from core.yml `core.rewards.attack_town`
* **konquest.directive.armor**
> Receive a reward for crafting a set of iron armor, from core.yml `core.rewards.craft_armor`
* **konquest.directive.build**
> Receive a reward for building structures in a town, from core.yml `core.rewards.build_town`
* **konquest.directive.capture**
> Receive a reward for capturing an enemy town, from core.yml `core.rewards.capture_town`
* **konquest.directive.claim**
> Receive a reward for claiming your first 5 chunks, from core.yml `core.rewards.claim_land`
* **konquest.directive.enchant**
> Receive a reward for enchanting tools and weapons, from core.yml `core.rewards.enchant_item`
* **konquest.directive.golem**
> Receive a reward for creating an iron golem in a town, from core.yml `core.rewards.create_golem`
* **konquest.directive.kill**
> Receive a reward for killing an enemy player, from core.yml `core.rewards.kill_enemy`
* **konquest.directive.settle**
> Receive a reward for settling your first town, from core.yml `core.rewards.settle_town`


