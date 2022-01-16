# Konquest Guilds
A guild is a group of players in the same kingdom. Towns are included as part of a guild if the town lord is a guild member. Guilds pay their members based on the land and population of all member towns. Guilds also offer basic diplomacy, to restrict some trade with friendly guilds or make temporary peace with enemy guilds.

## Guild Summary
* A player can optionally join or create a guild. A player can choose to not be a member of any guild.
* A player can only be a member of one guild at a time.
* Guilds have a guild master with full control of the guild. There are also guild officers, which can add/kick members and control relationships with other guilds.
* Guilds have a specialization, which is one of the villager professions (armorer, librarian, etc.). Villagers with this profession give discounts inside of guild town land.
* Guilds make periodic payments to their members, with bonus payment to officers and the master.
* Guilds have relationships with all other guilds: hostile or armistice with enemy guilds; treaty or sanction with friendly guilds.

## Guild Command and Menu
Use the guild command, **/k guild** or **/k g**, to do anything related to guilds. The guild menu is the primary GUI menu for managing a guild. To open the menu, use **/k guild** or **/k guild menu**. Creating a new guild with **/k guild create (name)** will also open the menu. For more info about the command, see the [commands](https://github.com/Rumsfield/konquest-doc/wiki/Commands#k-guild-menucreateaddkickrename-name) page.

### Menu Layout
There are 3 different views of the guild menu, depending on your current status within your guild (or lack of a guild):
1. Member view - 1 row of options: Join, Leave, Invites, List
2. Officer view - 2 rows of options: Join, Leave, Invites, List, Relationships, Requests
3. Master view - 3 rows of options: Join, Leave, Invites, List, Relationships, Requests, Promote, Demote, Transfer, Specialization, Open, Disband

| Option | Who Can Use? | Description |
| --- | --- | --- |
Join | No Guild | Choose from a list guilds to request to join.
Leave | Member, Officer | Leave your current guild.
Invites | No Guild, Member, Officer, Master | View a list of guilds that have invited you to join.
List | No Guild, Member, Officer, Master | View a list of all guilds.
Relationships | Officer, Master | View a list of all guilds, with their status towards your guild and your status towards theirs.
Requests | Officer, Master | Approve or deny a list of players that request to join your guild.
Promote | Master | Make a guild member into an officer.
Demote | Master | Make a guild officer into a member.
Transfer | Master | Give ownership of the guild to a new guild master.
Specialization | Master | Change the guild profession.
Open | Master | Make the guild open to all players who request to join, or closed to require invites.
Disband | Master | Delete your guild.

## Guild Features
Here are more detailed explanations of the different guild features.

### Guild Payments
One of the main benefits of being in a guild can be receiving periodic Favor as passive income. Guild payments are given every `core.guilds.pay_interval_seconds` seconds, with a maximum amount of Favor limited by `core.guilds.pay_limit`. Payments are based on:
* Player's total land of their towns: `core.guilds.pay_per_chunk` core.yml config option
* Player's total population of their towns: `core.guilds.pay_per_resident` core.yml config option 

Every guild member receives a payment of (`core.guilds.pay_per_chunk` x **member's lord towns land**) + (`core.guilds.pay_per_resident` x **member's lord town population**), up to a maxmimum of `core.guilds.pay_limit`, every `core.guilds.pay_interval_seconds` seconds.