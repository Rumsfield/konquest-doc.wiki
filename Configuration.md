# Konquest Configuration and Data Files
The Konquest plugin creates several files within the "plugins/Konquest" folder. Some are used for plugin configuration settings, and others are used to store data like Kingdom land or player stats. The files include:
* data folder
  * _camps.yml_ - Data storage for camp info. DO NOT MODIFY
  * _kingdoms.yml_ - Data storage for kingdom info. DO NOT MODIFY
  * _KonquestDatabase.db_ - Data storage for player info, including stats, directives and other player data. Used when `core.database.connection` is set to "sqlite". DO NOT MODIFY
  * _ruins.yml_ - Data storage for ruin info. DO NOT MODIFY
* **core.yml** - Main plugin configuration settings.
* **loot.yml** - Monument loot table.
* **prefix.yml** - Custom prefix list.
* **shields.yml** - Supplemental plugin configuration settings for town shields and armors.
* **upgrades.yml** - Supplemental plugin configuration settings for town upgrades.

**Do not** modify files in the data folder. When the server is running, you can modify most settings and then use the **/k admin reload** command to have the changes take effect. Some config settings require a server restart. For details on the settings within the configuration YML files, refer to the comment header in each file. Copies of those comments are included below for convenience.

## SQL Database Options
Konquest supports the following SQL options:
* SQLite
* MySQL

The **core.yml** configuration contains options for SQL database type. By default, Konquest uses SQLite:
```
core:
  database:
    connection: sqlite
    mysql:
      hostname: localhost
      port: 3306
      database: example_database
      username: example_user
      password: example_password
      properties: []
```
If MySQL is desired, then it is your responsibility to create a database within a MySQL server (e.g. `$ mysql> CREATE DATABASE Konquest;`) and set the appropriate options in **core.yml**. Optional properties may be specified, such as SSL settings:
```
core:
  database:
    connection: mysql
    mysql:
      hostname: localhost
      port: 3306
      database: Konquest
      username: admin
      password: password
      properties:
      - autoReconnect=true
      - useSSL=false
```
**If you switch database types, data will not be transferred from one database to the other.** For example, if a server running Konquest with SQLite already had players join and increased their stats, and then the database type switched to MySQL, all of the player data would be reset. Players would have to re-join kingdoms and all stats/directives would be cleared to 0. If you wish to transfer data between SQL database types (e.g. SQLite to MySQL) then you are responsible for figuring out how to do that.

## core.yml
```
# Core Konquest Settings
#    (*) means the server must be restarted for a change to take effect, else use the "/k admin reload" command. NEVER USE /reload.
#    [LEGACY] means a setting is not used in the current version, but still exists to support backwards compatability with previous Konquest versions.
#    [EXPERIMENTAL] means a setting is new and has had limited testing, use with caution.
#    Lines that begin with "#" (the entire top-half of this file) are comments and do not control any settings.
# 
# language*:                        Language file selection, must match a file name in the /lang folder (e.g. english for lang/english.yml)
# core:
#  debug*:                          Enable debug messages for verbose console messages (true/false)
#  world_name*:                     [LEGACY] Primary world name for kingdoms and towns created before v0.3.0 (string)
#  world_blacklist*:                World names where kingdoms and towns cannot exist (string list, use [] to disable)
#  world_blacklist_reverse*:        Reverse world_blacklist into a whitelist, where listed world names become the only worlds where kingdoms and towns can exist (true/false)
#  world_blacklist_ignore*:         [EXPERIMENTAL] Ignore all Konquest protections in blacklist worlds, basically making the worlds into vanilla (true/false)
#  save_interval*:                  Save interval in minutes, 0 to disable (integer >= 0)
#  community_link:                  URL which will appear in the /k community link icon (string)
#  accomplishment_prefix:           Enable the usage of accomplishment prefixes applied to player names (true/false)
#  directive_quests:                Enable the "/k quest" command and built-in quest rewards (true/false)
#  travel_wild_random_radius:       Radius in blocks from the center of the primary world for random wild travel (0 to disable, integer >= 0)
#  placeholder_request_limit:       Minimum time in seconds between placeholder requests, use lower values for faster update rates but more lag (0 to disable, integer >= 0)
#  chat:
#     tag:                          Text tag for all Konquest plugin messages. Use '' to disable. Use & for color codes, or hex #000000. ('string')
#     message:                      Chat message format used for all players. Use %PREFIX%, %SUFFIX%, %KINGDOM%, %TITLE% and %NAME% as placeholders. Use & for color codes, or hex #000000. ('string')
#     name_team_color:              Use team colors (red, green, yellow) for %NAME% format, else use colors from message string (true/false)
#     enable_format:                Enable Konquest formatting chat messages, which overrides all other plugin chat formatting (true/false)
#     priority:                     Set the priority of Konquest's chat message formatting. Set to high to allow other plugins to modify chat first (LOWEST, LOW, NORMAL, HIGH, HIGHEST)
#  database:
#      connection:                  Database connection type (sqlite or mysql)
#      mysql:
#        hostname:                  MySQL database hostname
#        port:                      MySQL database port number
#        database:                  MySQL database name
#        username:                  MySQL database username
#        password:                  MySQL database password
#        properties:                MySQL connection properties as a string list (e.g. ["autoReconnect=true","useSSL=false"])
#  integration:
#    quickshop*:                    Enable plugin integration with QuickShop (true/false)
#    luckperms*:                    Enable plugin integration with LuckPerms (true/false)
#    dynmap*:                       Enable plugin integration with Dynmap (true/false)
#  kingdoms:
#    capital_suffix*:               Suffix to be appended to Kingdom names which will be the name of the Capital city (string)
#    capital_pvp:                   Allow player damage in capitals (true/false)
#    capital_use:                   Allow players to interact with blocks and containers in capitals (true/false)
#    capital_build:                 Allow players to build inside of capitals (true/false)
#    capital_portal:                Allow Nether portals within kingdom capital land (true/false)
#    capital_mobs:                  Allow all mob types to spawn within kingdom capital land (true/false)
#    protect_containers_use:        Prevent players in other kingdoms using containers in claimed land (true/false)
#    protect_containers_break:      Prevent players in other kingdoms breaking containers in claimed land (true/false)
#    no_enemy_enter:                Prevent enemy players from entering Kingdom Capitals (true/false)
#    no_enemy_travel:               Prevent enemy players from traveling within Kingdom territory (true/false)
#    no_enemy_edit_offline:         Prevent enemy players from breaking any blocks in a Kingdom with no players online (true/false)
#    no_enemy_edit_offline_warmup:  Time in seconds when a Kingdom is protected from when the minimum player disconnects (integer >= 0)
#    no_enemy_edit_offline_minimum: Number of players required for a Kingdom to be protected (integer >= 0)
#    no_enemy_ender_pearl:          Prevent enemy players from throwing ender pearls into kingdom territory (true/false)
#    smallest_exp_boost_percent:    Percentage boost EXP gain for the smallest kingdom (0 to disable, 0 - 100)
#    offline_timeout_days:          Time in days a player must be offline to be inactive, and removed from towns and camps (0 to disable, integer >= 0)
#    offline_timeout_exile:         Remove inactive players from their kingdoms and exile them as barbarians (true/false)
#    golem_attack_enemies:          Force iron golems to attack enemy players (true/false)
#    attack_friendly_golems:        Allow players to attack iron golems inside of friendly towns (true/false)
#    max_player_diff:               Kingdoms with this many players more than other Kingdoms will not accept new players (0 to disable, integer >= 0)
#    allow_exile_switch:            Allow barbarians to join any kingdom, even when exiled (true) or prevent exiled barbarians from switching kingdoms (false) (true/false)
#    per_kingdom_join_permissions:  When true, players must have a permission "konquest.join.<kingdom>" to join specific kingdoms, e.g. "konquest.join.rome" to join the kingdom Rome (true/false)
#    wild_pvp:                      Allow player damage in the wild (true/false)
#    wild_use:                      Allow players to interact with blocks and containers in the wild (true/false)
#    wild_build:                    Allow players to build in the wild (true/false)
#  towns:
#    min_settle_height:             Minimum height level for new town settlements (0 to disable, 0 - 256)
#    max_settle_height:             Maximum height level for new town settlements (0 to disable, 0 - 256), Note, if max_settle_height is less than min_settle_height, things might break!
#    min_distance_town:             Minimum distance in chunks between Towns and other Towns (0 to disable, integer >= 0)
#    min_distance_capital:          Minimum distance in chunks between Towns and Capitals (0 to disable, integer >= 0)
#    max_distance_all:              Maximum distance in chunks between Towns and all other territory (0 to disable, integer >= 0)
#    max_size:                      Maximum distance in chunks between land claims and the town center monument (0 to disable, integer >= 0)
#    init_radius:                   Radius of initial settlements. Initial chunk area will be (2r-1)^2 chunks squared (integer >= 1)
#    capture_upgrades:              Allow town upgrades to remain when the town is captured (true/false)
#    capture_cooldown:              Time in seconds before a town can be captured again (integer >= 0)
#    raid_alert_cooldown:           Time in seconds between raid alerts for Towns (integer >= 0)
#    travel_cooldown:               Time in seconds for travel cool-down (integer >= 0)
#    enable_upgrades:               Enable town upgrades and the upgrade GUI menu (true/false)
#    enable_shields:                Enable town shields, which prevent all enemy attacks, in the shield GUI menu (true/false)
#    enable_armor:                  Enable town armor, which prevents a limited number of enemy block edits, in the shield GUI menu (true/false)
#    shields_while_attacked:        Allow shields to be charged charged while a town is under attack (true/false)
#    armor_while_attacked:          Allow armor to be applied while a town is under attack (true/false)
#    shields_add:                   Allow new shields to add onto existing shields when true, else require shields to deplete before charging again (true/false)
#    armor_add:                     Allow new armor to add onto existing armor when true, else require armor to deplete before applying again (true/false)
#    max_shields:                   Maximum shield duration in seconds that a town can have (0 to disable, integer >= 0)
#    max_armor:                     Maximum armor amount in blocks that a town can have (0 to disable, integer >= 0)
#    barbarians_destroy:            Allow barbarian players to destroy towns when true, else prevent barbarians from attacking town monuments (true/false)
#    enemy_glow:                    Apply the Glowing effect to enemies that break blocks within a town (true/false)
#    town_mobs:                     Allow all mob types to spawn within town land (true/false)
#  plots:
#    enable*:                       Enable town plots (true/false)
#    max_size:                      Maximum plot size in chunks (0 to disable, integer >= 0)
#    allow_build:                   Allow all town residents to build in any town plot (true/false)
#    allow_containers:              Allow all town residents to access containers in any town plot (true/false)
#    ignore_knights:                Allow town knights to ignore plot protections (true/false)
#  exile:
#    remove_favor:                  Set a player's currency balance to 0 when exiled (true/flase)
#    remove_stats:                  Remove all stats and accomplishment prefixes from a player when exiled (true/false)
#    random_wild:                   Teleport a player to a random location in the wild of their current world upon exile (true/false)
#  camps:
#    enable:                        Allow barbarian players to create a camp from placed beds (true/false)
#    init_radius:                   Radius of camps for barbarians. Initial chunk area will be (2r-1)^2 chunks squared (integer >= 0)
#    protect_containers:            Prevent players, except for camp owner, from using or breaking containers in camp land (true/false)
#    no_enemy_edit_offline:         Prevent enemy players from breaking any blocks in camps when owners are offline (true/false)
#    no_enemy_edit_offline_warmup:  Time in seconds when a camp is protected from when the owner disconnects (integer >= 0)
#    clan_enable:                   [EXPERIMENTAL] Enable camp clans when barbarian camps are placed next to each other (true/false)
#    clan_allow_containers:         [EXPERIMENTAL] Allow barbarians to access containers in camps from the same clan, CAN BE ABUSED! (true/false)
#    clan_allow_edit_offline:       [EXPERIMENTAL] Allow barbarians to edit blocks in offline-protected camps from the same clan, CAN BE ABUSED! (true/false)
#  monuments:
#    critical_block*:               Blocks which must be destroyed to capture a town monument (Material, https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html, e.g. for obsidian, enum is OBSIDIAN)
#    destroy_amount:                Amount of each destroy_blocks that must be destroyed to capture a town monument (integer >= 0)
#    damage_regen:                  The time in seconds it takes a damaged monument to regenerate after being attacked (integer >= 0)
#    loot_refresh:                  Time in seconds between monument loot refresh (integer >= 0)
#    loot_count:                    Number of loot items to appear in monument loot chests (integer >= 0)
#  ruins:
#    critical_block*:               Blocks which must be destroyed to capture a ruin (Material, https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html, e.g. for obsidian, enum is OBSIDIAN)
#    capture_cooldown:              Time in seconds between ruin captures (integer >= 0)
#    respawn_cooldown:              Time in seconds for ruin golems to respawn (integer >= 0)
#    capture_reward_favor:          Amount of Favor rewarded to players upon ruin capture (integer >= 0)
#    capture_reward_exp:            Amount of experience rewarded to players upon ruin capture (integer >= 0)
#  favor:
#    cost_spy:                      Cost to use the spy command (decimal >= 0)
#    cost_settle:                   Cost to settle a new Town (decimal >= 0)
#    cost_settle_increment:         Additional cost for each town settled (decimal >= 0)
#    cost_rename:                   Cost to rename a Town (decimal >= 0)
#    cost_claim:                    Cost to claim land (decimal >= 0)
#    cost_travel:                   Cost to travel (decimal >= 0)
#    cost_travel_per_chunk:         Additional cost to travel per-chunk (decimal >= 0)
#    cost_travel_world:             Cost to travel between worlds (decimal >= 0)
#    allow_travel_always:           Allow players to travel even when they can't pay the cost (true/false)
#    rewards:
#      settle_town:                 Quest reward for settling a town, requires konquest.directive.settle permission (integer >= 0)
#      claim_land:                  Quest reward for claiming land, requires konquest.directive.claim permission (integer >= 0)
#      build_town:                  Quest reward for building in a town, requires konquest.directive.build permission (integer >= 0)
#      create_golem:                Quest reward for creating an iron golem in a friendly town, requires konquest.directive.golem permission (integer >= 0)
#      craft_armor:                 Quest reward for crafting iron armor, requires konquest.directive.armor permission (integer >= 0)
#      enchant_item:                Quest reward for enchanting an item, requires konquest.directive.enchant permission (integer >= 0)
#      attack_town:                 Quest reward for attacking an enemy town, requires konquest.directive.attack permission (integer >= 0)
#      capture_town:                Quest reward for capturing an enemy town, requires konquest.directive.capture permission (integer >= 0)
#      kill_enemy:                  Quest reward for killing an enemy, requires konquest.directive.kill permission (integer >= 0)
#      defend_raid:                 Reward for defending a town from attack, does not require any permission (integer >= 0)
#  combat:
#    prevent_command_on_proximity:  Enable combat tagging when enemies are in close priximity (true/false) (NOT CURRENTLY IMPLEMENTED)
#    prevent_command_on_damage:     Enable combat tagging when damaged by an enemy (true/false)
#    enemy_proximity_chunks:        Distance in chunks for proximity combat tag (integer >= 0) (NOT CURRENTLY IMPLEMENTED)
#    enemy_damage_cooldown_seconds: Time in seconds for combat tag cooldown (integer >= 0)
#    prevent_command_list:          List of commands to prevent while combat tagged, each command belongs on its own line, e.g. - home (string list)
# 
# /!\ DO NOT MODIFY VERSION /!\
```

## upgrades.yml
```
# Town Upgrades
# Instructions: Change costs and populations values for each upgrade level.
#   Set a costs line to -1 to disable that upgrade's level. DO NOT add or remove lines.
#   For example: Loot upgrade level 1 costs 100, level 2 costs 200, level 3 is disabled.
#      loot:
#        costs:
#        - 100
#        - 200
#        - -1
# Upgrades:
#   loot:         Monument Loot
#     Level 1:    Adds 1 more loot item per chest
#     Level 2:    Adds 2 more loot items per chest
#     Level 3:    Adds 3 more loot items per chest
#   drops:        Animal Drops
#     Level 1:    Animal mobs drop 1 more item
#   fatigue:      Enemy Fatigue
#     Level 1:    Enemies get mining fatigue 2
#   counter:      Counter-Intelligence
#     Level 1:    Prevent spy maps from locating this town
#     Level 2:    Prevent compasses from pointing to this town
#   health:       Health Buff
#     Level 1:    Adds 1 heart to friendly health bars
#     Level 2:    Adds 2 hearts to friendly health bars
#     Level 3:    Adds 3 hearts to friendly health bars
#   damage:       Prevent Damage
#     Level 1:    Prevents all fire spread
#     Level 2:    Prevents all explosions
#   watch:        Town Watch
#     Level 1:    Prevents enemy raids unless at least 1 resident is online
#     Level 2:    Prevents enemy raids unless at least 2 residents are online
#     Level 3:    Prevents enemy raids unless at least 3 residents are online
#   enchant:      Better Enchantments
#     Level 1:    Raises enchantment offers by 1 level
# 
# /!\ DO NOT MODIFY VERSION /!\
```

## shields.yml
```
# Town Shields & Armor
# Instructions: Set up each town shield and armor option in this file. Each option has a name, charge and cost-per-resident.
# You may add more options, or remove the default ones. The format is below. Replace text in <> with your own values.
# 
# shields:
#   <name>:
#     charge: <shield duration in seconds>
#     cost: <favor cost per town resident>
# armors:
#   <name>:
#     charge: <armor amount in blocks>
#     cost: <favor cost per town resident>
# 
# You can change existing names (Short, Light, etc), charges and costs, and add more options under shields and armors.
# Names can have spaces.
# Lines that begin with "#" (like this one) are comments, and do not change any settings.
# Use a YAML parser to make sure this file is correctly formatted with no errors, like https://yaml-online-parser.appspot.com/
# 
```

## loot.yml
```
# Loot Table
# Instructions: There are 3 categories of loot: items, potions and enchanted_books. Modify, add or remove entries
#    from each category. You may remove all entries from a category. The format is:
# 
#   loot:
#     items:
#       <MATERIAL>:                 # Must be from this list: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
#         amount: <integer>         # The number of items in the stack
#         weight: <integer>         # The relative probability weight, 0 to disable
#     potions:
#       <POTION>:                   # Must be from this list: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionType.html
#         upgraded: <boolean>       # true/false, is this potion level 2?
#         extended: <boolean>       # true/false, is this potion extended in time?
#         weight: <integer>         # The relative probability weight, 0 to disable
#     enchanted_books:
#       <ENCHANTMENT>:              # Must be from this list: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
#         level: <integer>          # The enchantment level, 0 to randomly choose any level
#         weight: <integer>         # The relative probability weight, 0 to disable
# 
# The relative probability weight is the chance that the entry is chosen as loot. This percent probability is
# calculated by the weight of the individual entry divided by the sum of all weights. For example, in this default
# table, GOLD_INGOT has a weight of 4, and the sum of all weights is 150, so the percent probability of GOLD_INGOT
# is (4/150) * 100 = 2.67%. Entries with larger weights are more likely to be chosen as loot.
# 
```

## prefix.yml
```
# Custom Prefix List
# Instructions: Set up all custom prefixes in this list. Each prefix requires a permission to use, konquest.prefix.<LABEL>. The list format
#   is below. Each prefix has a label, name and cost.
# 
#   prefix:
#     <LABEL>:                  # A unique identifier for the prefix.
#       name: <string>          # The name that appears in chat, allows color codes. https://minecraft.fandom.com/wiki/Formatting_codes
#       cost: <integer>         # The cost in favor to apply, can be 0.
# 
# WARNING! If you change a LABEL after players have already purchased it, then they will lose it! You may change names and costs.
# 
```