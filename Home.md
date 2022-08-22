![Konquest](https://github.com/Rumsfield/konquest-doc/blob/main/img/logo/konquest_banner.png)

[Official Spigot Link](https://www.spigotmc.org/resources/konquest.92220/)

[Official Discord](https://discord.gg/mTgtdrznB9)

[Konquest API Javadoc](https://rumsfield.github.io/konquest-doc/)

# Plugin Summary
Konquest is a land-claiming and territory control plugin for survival Minecraft. As a part of server setup, admins define a set of global persistent Kingdoms, which act as groups/teams that players can join. **Players cannot make their own Kingdoms, but instead make towns as part of the kingdom teams.** By default, a Kingdom is the enemy of all other Kingdoms. Players can settle multiple Towns in the world, which are part of the player's Kingdom. Towns are regions of the world that belong to a Kingdom, and are composed of an area of chunks. The center chunk of every town contains a special server-spawned structure called a Monument. The Monument is built by admins per-Kingdom as a part of server setup, and gets copy-pasted into new Towns. If players from an enemy Kingdom destroy the critical parts of the Monument, the Town switches ownership to the attacker’s Kingdom. Every Kingdom and player has a score which is based on the number of Towns, claimed land and economy.

Plugin concepts, configuration, commands and more details are broken out into their own wiki pages, which can be accessed in the navigation pane to the right. Next, see the [Concepts](https://github.com/Rumsfield/konquest-doc/wiki/Concepts) page.

For frequently asked questions, see [FAQ](https://github.com/Rumsfield/konquest-doc/wiki/FAQ).

## Versions
The [latest](https://github.com/Rumsfield/konquest-doc/wiki/History) Konquest version only supports the following Spigot/Paper versions. Other server versions have not been tested and are not guaranteed to work.
* 1.16.4
* 1.16.5
* 1.17
* 1.17.1
* 1.18
* 1.18.1
* 1.18.2
* 1.19
* 1.19.1
* 1.19.2

**It is highly recommended to use [Paper](https://papermc.io/downloads) servers, which improve chunk load times especially in Minecraft 1.17.**

## Dependencies
These are other plugins that must be included on the server which Konquest relies upon. A "Hard Dependency" is a plugin that must be included, or Konquest will not work. A "Soft Dependency" is a plugin which can provide additional features to Konquest but is **optional**.

Hard Dependencies - You must have these!
| Plugin | Recommended Version |
| --- | --- |
[ProtocolLib](https://ci.dmulloy2.net/job/ProtocolLib/lastSuccessfulBuild/) | Latest
[Vault](https://www.spigotmc.org/resources/vault.34315/) | 1.7.3
Any [economy](https://github.com/Rumsfield/konquest-doc/wiki/Economy) plugin which uses Vault (like [EssentialsX](https://www.spigotmc.org/resources/essentialsx.9089/)) | Latest

Soft Dependencies - Optional add-ons
| Plugin | Recommended Version |
| --- | --- |
[QuickShop](https://www.spigotmc.org/resources/quickshop-reremake-1-16-ready-multi-currency.62575/) | 4.0.9.10
[LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/) | Latest
[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | Latest
[Dynmap](https://www.spigotmc.org/resources/dynmap.274/) | Latest
[DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) | Latest

## First-Time Installation
1. Download the current plugin JAR file from the Spigot resource page and place it into the server's "plugins" folder.
2. Ensure that all **hard dependencies** listed above are also included in the "plugins" folder.
3. Run the server, then stop the server. Konquest will create its default configuration files in the "plugins/Konquest" folder.
4. Edit the core.yml and upgrades.yml configuration files to your liking. Then start the server again.
5. Follow the [Konquest Setup Guide](https://github.com/Rumsfield/konquest-doc/wiki/Setup) page on how to set up your kingdoms on the server.

### A Note on Server Online-Mode
**Konquest has only been tested with `online-mode` set to TRUE.** The server's `online-mode` setting in [server.properties](https://minecraft.fandom.com/wiki/Server.properties#Java_Edition_2) **must not change** once the Konquest plugin has been installed and players have joined the server. Konquest keeps track of players by their UUID, and the `online-mode` setting affects how UUIDs are provided.
* When `online-mode` is set to true, a player's UUID is fetched from their Mojang account and is always the same.
* When `online-mode` is set to false, a player's UUID is newly generated based on their current name. When a player changes their name, their offline UUID changes too. The offline UUID is always different than the online Mojang UUID.

**When `online-mode` is changed after Konquest is installed and players have already joined, the [data storage files](https://github.com/Rumsfield/konquest-doc/wiki/Configuration) become corrupted. You must then shut down the server and delete the plugins/Konquest folder. Upon server start, Konquest will create new default files.**

## Installing Updates
1. Replace the previous Konquest JAR file in the "plugins" folder with the newer version.
2. Run the server and then stop the server. Konquest should rename your original core.yml and upgrades.yml files to include the original version in the name. The plugin also saves new core.yml and upgrades.yml files with current default values.
3. Edit the new core.yml and upgrades.yml configuration files to your liking.

## Metrics
As of Konquest version 0.4.1, the plugin uses [bStats](https://bstats.org/) to gather anonymous statistics about your server using open-source software. This helps provide insight into how Konquest is being used and aids in the future development of the plugin. To disable bStats metrics gathering, open the file /plugins/bStats/config.yml in your server directory and set `enabled: false`.

The Konquest bStats statistics page is [here](https://bstats.org/plugin/bukkit/Konquest/11980). Only servers using version 0.4.1 or newer will contribute to the statistics page.

## This plugin is in BETA and has been written from scratch, so expect there to be bugs and issues.
I have chosen to keep the source code for this plugin on a private repository for now. That may change in the future.
Please use the [Issues](https://github.com/Rumsfield/konquest-doc/issues) tracker of this repository to submit any bugs, problems or feature requests. Thank you.

