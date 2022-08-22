# core.yml Configuration

This is the core.yml configuration file for Konquest, which contains almost all plugin options. Note the following:
* (*) means the server must be restarted for a change to take effect, else use the "/k admin reload" command. **NEVER USE /reload.**
* [LEGACY] means a setting is not used in the current version, but still exists to support backwards compatibility with previous Konquest versions.
* [EXPERIMENTAL] means a setting is new and has had limited testing, use with caution.

```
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
#  reset_legacy_health:             Reset player hearts to 20 if base value is greater than 20 on player join (true/false)
#  placeholder_request_limit:       Minimum time in seconds between placeholder requests, use lower values for faster update rates but more lag (0 to disable, integer >= 0)
#  player_nametag_format:           Enable player nametag colors. This may override other plugin nametag formatting (true/false)
#  chat:
#     tag:                          Text tag for all Konquest plugin messages. Use '' to disable. Use & for color codes, or hex #000000. ('string')
#     message:                      Chat message format used for all players. Use %PREFIX%, %SUFFIX%, %KINGDOM%, %TITLE% and %NAME% as placeholders. Use & for color codes, or hex #000000. ('string')
#     kingdom_team_color:           Use team colors (red, green, yellow) for %KINGDOM% format, else use colors from message string (true/false)
#     name_team_color:              Use team colors (red, green, yellow) for %NAME% format, else use colors from message string (true/false)
#     enable_format:                Enable Konquest formatting chat messages, which overrides all other plugin chat formatting (true/false)
#     priority:                     Set the priority of Konquest's chat message formatting. Set to high to allow other plugins to modify chat first (LOWEST, LOW, NORMAL, HIGH, HIGHEST)
#  colors:                          The following colors MUST match a ChatColor enum: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/ChatColor.html
#    friendly_primary*:             The primary color that players see for their own kingdom.
#    friendly_secondary*:           The secondary color that players see for their own kingdom.
#    enemy_primary*:                The primary color that players see for enemy kingdoms.
#    enemy_secondary*:              The secondary color that players see for enemy kingdoms.
#    armistice_primary*:            The primary color that players see for enemy players/towns with an armistice.
#    armistice_secondary*:          The secondary color that players see for enemy players/towns with an armistice.
#    barbarian*:                    The color that all players see for barbarians.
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
#    discordsrv*:                   Enable plugin integration with DiscordSRV (true/false)
#    discordsrv_options:
#      raid_alert_direct:           Send a direct message in Discord to all kingdom members, online and offline, when a critical block is broken in a town monument (true/false)
#      raid_alert_channel:          Send a message to the linked kingdom channel in Discord when a critical block is broken in a town monument (true/false)
#  travel:
#    enable:
#      towns:                       Allow players to travel to towns with the travel command (true/false)
#      capital:                     Allow players to travel to their capital with the travel command (true/false)
#      home:                        Allow players to travel to their bed home with the travel command (true/false)
#      camp:                        Allow players to travel to their barbarian camp with the travel command (true/false)
#      wild:                        Allow players to travel to the wild with the travel command (true/false)
#    wild_radius:                   The radius in blocks to choose a random wild location (integer >= 0)
#    wild_center_x:                 The center X coordinate to choose a random wild location (any integer)
#    wild_center_z:                 The center Z coordinate to choose a random wild location (any integer)
#    warmup:                        The number of seconds a player must wait from using the travel command to being teleported (integer >= 0)
#    cancel_on_move:                Whether to cancel a travel warmup if the player moves to another block (true/false)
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
#    exile_cooldown:                Time in seconds that players must wait before using the exile command repeatedly (integer >= 0)
#    join_cooldown:                 Time in seconds that players must wait before using the join command repeatedly (integer >= 0)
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
#    settle_checks_depth:           Depth below the monument base in blocks to check for excess air when settling a new town (0 to disable, integer >= 0)
#    settle_check_flatness:         Maximum height difference in blocks in the chunks of new town settlements (-1 to disable, integer >= 0)
#    init_radius:                   Radius of initial settlements. Initial chunk area will be (2r-1)^2 chunks squared (integer >= 1)
#    capture_upgrades:              Allow town upgrades to remain when the town is captured (true/false)
#    capture_cooldown:              Time in seconds before a town can be captured again (integer >= 0)
#    raid_alert_cooldown:           Time in seconds between raid alerts for Towns (integer >= 0)
#    travel_cooldown:               Time in seconds for travel cool-down (integer >= 0)
#    enable_upgrades:               Enable town upgrades and the upgrade GUI menu (true/false)
#    enable_armor:                  Enable town armor, which prevents a limited number of enemy block edits, in the shield GUI menu (true/false)
#    enable_shields:                Enable town shields, which prevent all enemy attacks, in the shield GUI menu (true/false)
#    armor_tnt_damage:              The number of armor points that each block destroyed by TNT removes from the town's armor (integer >= 0)
#    shields_while_attacked:        Allow shields to be charged charged while a town is under attack (true/false)
#    armor_while_attacked:          Allow armor to be applied while a town is under attack (true/false)
#    shields_add:                   Allow new shields to add onto existing shields when true, else require shields to deplete before charging again (true/false)
#    armor_add:                     Allow new armor to add onto existing armor when true, else require armor to deplete before applying again (true/false)
#    max_shields:                   Maximum shield duration in seconds that a town can have (0 to disable, integer >= 0)
#    max_armor:                     Maximum armor amount in blocks that a town can have (0 to disable, integer >= 0)
#    shield_new_towns:              Free shield duration in seconds for all newly settled towns (0 to disable, integer >= 0)
#    barbarians_destroy:            Allow barbarian players to destroy towns when true, else prevent barbarians from attacking town monuments (true/false)
#    enemy_glow:                    Apply the Glowing effect to enemies that break blocks within a town (true/false)
#    town_mobs:                     Allow all mob types to spawn within town land (true/false)
#    armor_blacklist_enable:        Enable the armor blacklist, which excludes certain blocks from counting against town armor (true/false)
#    armor_blacklist_reverse:       Change the blacklist into a whitelist (true/false)
#    armor_blacklist:               List of block materials in the armor blacklist (Material, https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)
#  plots:
#    enable*:                       Enable town plots (true/false)
#    max_size:                      Maximum plot size in chunks (0 to disable, integer >= 0)
#    allow_build:                   Allow all town residents to build in any town plot (true/false)
#    allow_containers:              Allow all town residents to access containers in any town plot (true/false)
#    ignore_knights:                Allow town knights to ignore plot protections (true/false)
#  guilds:
#    enable:                      Enable the guilds feature (true/false)
#    pay_interval_seconds:        Time in seconds between guild payments (0 to disable, integer >= 0)
#    pay_per_chunk:               Amount of Favor per land chunk of towns belonging to guild members, to include in guild payments (decimal number >= 0)
#    pay_per_resident:            Amount of Favor per population of towns belonging to guild members, to include in guild payments (decimal number >= 0)
#    pay_limit:                   The maximum amount of Favor a player can receive from a guild payment (0 to disable, integer >= 0)
#    bonus_officer_percent:       Percentage between 0 and 100 of normal guild payment to pay guild officers as a bonus (0 to disable, 0 <= integer <= 100)
#    bonus_master_percent:        Percentage between 0 and 100 of normal guild payment to pay the guild master as a bonus (0 to disable, 0 <= integer <= 100)
#    discount_enable:             Enable villager trade discounts based on guild specialization professions (true/false)
#    discount_percent:            Percentage between 0 and 100 of item amount to discount from villager trades (0 to disable, 0 <= integer <= 100)
#    discount_stack:              Allow normal per-player villager discounts to add to guild specialization discounts (true/false)
#  exile:
#    remove_favor:                  Set a player's currency balance to 0 when exiled (true/flase)
#    remove_stats:                  Remove all stats and accomplishment prefixes from a player when exiled (true/false)
#    teleport_wild:                 Teleport a player to a random location in the wild of their current world upon exile (true/false)
#    teleport_world_spawn:          Teleport a player to the world spawn of their current world upon exile, teleport_wild must be false (true/false)
#  camps:
#    enable:                        Allow barbarian players to create a camp from placed beds (true/false)
#    init_radius:                   Radius of camps for barbarians. Initial chunk area will be (2r-1)^2 chunks squared (integer >= 0)
#    protect_containers:            Prevent players, except for camp owner, from using or breaking containers in camp land (true/false)
#    no_enemy_edit_offline:         Prevent enemy players from breaking any blocks in camps when owners are offline (true/false)
#    no_enemy_edit_offline_warmup:  Time in seconds when a camp is protected from when the owner disconnects (integer >= 0)
#    clan_enable:                   [EXPERIMENTAL] Enable camp clans when barbarian camps are placed next to each other (true/false)
#    clan_allow_containers:         [EXPERIMENTAL] Allow barbarians to access containers in camps from the same clan, CAN BE ABUSED! (true/false)
#    clan_allow_edit_offline:       [EXPERIMENTAL] Allow barbarians to edit blocks in offline-protected camps from the same clan, CAN BE ABUSED! (true/false)
#    enemy_glow:                    Apply the Glowing effect to enemies that break blocks within a camp (true/false)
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
#    no_golem_drops:                Prevent ruin golems from dropping items upon death (true/false)
#  favor:
#    cost_spy:                      Cost to use the spy command (decimal >= 0)
#    cost_settle:                   Cost to settle a new Town (decimal >= 0)
#    cost_settle_increment:         Additional cost for each town settled (decimal >= 0)
#    cost_rename:                   Cost to rename a Town (decimal >= 0)
#    cost_claim:                    Cost to claim land (decimal >= 0)
#    cost_travel:                   Cost to travel (decimal >= 0)
#    cost_travel_per_chunk:         Additional cost to travel per-chunk (decimal >= 0)
#    cost_travel_world:             Cost to travel between worlds (decimal >= 0)
#    cost_travel_camp:              Cost to travel to a barbarian camp (decimal >= 0)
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
#    guilds:
#      cost_create:                 Cost to create a new guild (decimal >= 0)
#      cost_rename:                 Cost to rename a guild (decimal >= 0)
#      cost_specialize:             Cost to change the specialization profession of a guild (decimal >= 0)
#      cost_relationship:           Cost to change relationship status with other guilds (decimal >= 0)
#  combat:
#    placeholder_tag:               The tag string used in placeholders (String)
#    prevent_command_on_proximity:  Enable combat tagging when enemies are in close priximity (true/false) (NOT CURRENTLY IMPLEMENTED)
#    prevent_command_on_damage:     Enable combat tagging when damaged by an enemy (true/false)
#    enemy_proximity_chunks:        Distance in chunks for proximity combat tag (integer >= 0) (NOT CURRENTLY IMPLEMENTED)
#    enemy_damage_cooldown_seconds: Time in seconds for combat tag cooldown (integer >= 0)
#    prevent_command_list:          List of commands to prevent while combat tagged, each command belongs on its own line, e.g. - home (string list)
```