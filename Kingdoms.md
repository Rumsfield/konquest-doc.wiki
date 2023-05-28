This page covers all details about kingdoms in Konquest.

## Overview
A Kingdom is a group of players that has a Capital and many Towns, which are used to claim land in the world. Kingdom members can travel (teleport) to any town in the kingdom, but they can only build in towns where they are a resident. Once a player joins a kingdom, they still need to be added as a resident to the capital or other towns in order to build in claimed land. Players cannot attack other towns in their kingdom, they can only attack towns in enemy kingdoms at war.

## Kingdom Types
There are two main types of kingdoms (**Player** or **Admin**), and two more types of kingdom behavior (**Standard** or **Peaceful**). This means there are 4 combinations of kingdom types and behaviors:
1. **Standard Player** Kingdom
2. **Standard Admin** Kingdom
3. **Peaceful Player** Kingdom
4. **Peaceful Admin** Kingdom

| Type | Created by | Has Master | Has Officers | Has Members | Managed by |
| --- | --- | --- | --- | --- | --- |
Player | Players, with `/k kingdom create` | Yes | Yes, promoted by master | Yes | Master, Officers
Admin | Admins, with `/k admin kingdom create` | No | Yes, promoted by admins | Yes | Admins

| Behavior | Set by | Members PvP | Members attack enemy towns | Kingdom's towns can be attacked | Kingdom can change diplomacy |
| --- | --- | --- | --- | --- | --- |
Standard | Default | Yes | Yes | Yes | Yes
Peaceful | Admins, with `/k admin flag` | No | No | No | No

The type and behavior of a kingdom can be viewed in-game through the kingdom info menu, `/k info (kingdom)`. The paper icon for kingdom properties shows **Admin Kingdom** and **Peaceful** indicators.

![](https://github.com/Rumsfield/konquest-doc/assets/13357300/8f98695c-4e4a-42d3-b33e-c13ca321f665)

The default gameplay is for players to create their own **Standard Player** kingdoms where the creator becomes the kingdom master, and the kingdoms members can pvp and attack other kingdoms through diplomacy. Admins can create **Standard Admin** or **Peaceful Admin** kingdoms in the server if they want to set up fixed kingdoms for players to join.

## Kingdom Membership
By default, players belong to no kingdom and are [barbarians](https://github.com/Rumsfield/konquest-doc/wiki/Barbarians). Players may become a member of a kingdom by creating their own or joining an existing one. Kingdoms have 3 types of membership:
1. Member - Joins the kingdom.
2. Officer - Member gets promoted by master.
3. Master - Created the kingdom, or transferred by previous master.

| Player | Settle Towns | Invite/Requests | Kick | Change Diplomacy | Promote/Demote Officers | Transfer Master | Open/Closed | Change Template | Disband |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Member  | Yes | No | No | No | No | No | No | No | No |
Officer | Yes | Yes | Yes | Yes | No | No | No | No | No |
Master  | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |

### Creating a Kingdom
If core.yml setting `core.kingdoms.create_admin_only: false`, players can create their own kingdoms using command `/k kingdom create (template) (name)`. There must be at least 1 valid [monument template](https://github.com/Rumsfield/konquest-doc/wiki/Setup) available to choose from when creating a kingdom. Once the kingdom is created, the player becomes the kingdom master. Creating a new kingdom also creates a new Capital territory (similar to a Town) with land claims and a [Monument](https://github.com/Rumsfield/konquest-doc/wiki/Concepts#konquest-core-concepts).

### Joining a Kingdom
Players use the **Kingdom Menu** to join and list kingdoms, using command `/k kingdom` or `/k kingdom menu`. The menu contents change depending on your current kingdom. By default, new players are Barbarians and have no kingdom. The menu will always contain a top row with at least 4 pages:
1. Join an existing kingdom (saddle)
2. Exile from your kingdom to become a Barbarian (arrow)
3. Respond to invitations to join other kingdoms (book)
4. View a list of all kingdoms in the server (paper)

![image](https://github.com/Rumsfield/konquest-doc/assets/13357300/8e72ed54-78f5-4308-8bc2-cb774c743522)

Clicking on the saddle brings you to the Join page, where you can choose from available kingdoms to join. Clicking on **open** kingdoms will join instantly. Clicking on **closed** kingdoms will send a request to join to the kingdom officers/master. A note on kingdom icon appearance:
* **Player** kingdoms are diamond helmets, **Admin** kingdoms are gold helmets.
* Kingdoms that are protected from attack have an enchantment effect, unprotected kingdoms do not.

![image](https://github.com/Rumsfield/konquest-doc/assets/13357300/60d65ac1-a7b6-4d7d-b73a-803f42c7cffb)

## Kingdom Management
Kingdoms have the following management features:

| Feature | Officer Access | Master Access | Command | Menu Icon |
| --- | --- | --- | --- | --- |
Invite players to join and become members | Yes | Yes | `/k kingdom invite (player)`
Kick members from the kingdom to exile them into Barbarians | Yes | Yes | `/k kingdom kick (player)`
Rename the kingdom | No | Yes | `/k kingdom rename (name)`
Change diplomatic relations with other kingdoms | Yes | Yes | `/k kingdom menu` | Gold Sword
Respond to requests by other players to join | Yes | Yes | `/k kingdom menu` | Glass Bottle
Promote and demote kingdom officers | No | Yes | `/k kingdom menu` | Diamond/Leather Horse Armor
Transfer master to another member/officer | No | Yes | `/k kingdom menu` | Elytra
Change to open (anyone can join) or closed (requires invite) | No | Yes | `/k kingdom menu` | Iron Door
Change the kingdom's monument template | No | Yes | `/k kingdom menu` | Anvil
Disband the kingdom and remove all towns | No | Yes | `/k kingdom menu` | Creeper Head

When the player is only a member, only the first menu row is visible. When the player is an officer, the first two rows are visible. When the player is the kingdom master, all 3 rows are visible.

![image](https://github.com/Rumsfield/konquest-doc/assets/13357300/8ec52f08-7cfd-4b80-8629-8286264c93bb)

### Monument Template
When a kingdom is created, it must use an available [monument template](https://github.com/Rumsfield/konquest-doc/wiki/Monument-Templates). The kingdom master can later change the template in the kingdom menu, shown below. Changing the template costs favor. The kingdom capital and all towns have a Monument structure that is copied from the template. Changing the template will update the Monument in the capital and all towns of the kingdom.

![image](https://github.com/Rumsfield/konquest-doc/assets/13357300/54a0aa58-7952-45e5-8ec9-26a868f69f34)

## Diplomacy
There are 4 diplomatic relationships: peace, war, trade and alliance. A kingdom officer or master can change relationships with any other (non-peaceful) kingdom. The default relation between kingdoms is peace. For an Admin kingdom, admins can set the relationships with other kingdoms and not promote any officers if they wish to keep the kingdom always at war, for instance.

Here are the features of each relationship.
| Relationship | Allow Town Capture | Allow PvP | Use Town Trade Specializations | Travel to Towns | Defensive Pact |
| --- | --- | --- | --- | --- | --- |
Peace    | No | No* | No | No | No
War      | Yes | Yes | No | No | No
Trade    | No | No | Yes | No | No
Alliance | No | No | Yes | Yes | Yes
* PvP during peace depends on core.yml option `core.kingdoms.allow_peaceful_pvp`

When kingdoms are at war, their members can fight in PvP combat and can attack towns to capture them. The kingdom relationship may only change to peace. If core.yml option `core.kingdoms.instant_war: true`, any kingdom can instantly initiate war when at peace, else both kingdoms must agree to change relationships. Player names and town borders will be colored based on `core.colors.enemy_primary` and `core.colors.enemy_secondary`.

When kingdoms are at peace (default), kingdom members cannot attack or capture towns. They can optionally PvP (`core.kingdoms.allow_peaceful_pvp`). If core.yml option `core.kingdoms.instant_peace: true`, any kingdom can instantly initiate peace when at war, else both kingdoms must agree to change relationships. Player names and town borders will be colored based on `core.colors.peaceful_primary` and `core.colors.peaceful_secondary`.

When kingdoms are in trade, kingdom members get access to trade specialization discounts. Villagers with the same profession as a town's trade specialization will give members of the other kingdom a discount on all trades. Both kingdoms must always agree to change relationships to trade. Player names and town borders will be colored based on `core.colors.trade_primary` and `core.colors.trade_secondary`.

When kingdoms are in an alliance, they get the benefits of trade plus the ability to travel to each other's towns. Lastly, they have a defensive pact
which means that if another kingdom declares war on one ally, the other will also go to war. Player names and town borders will be colored based on `core.colors.ally_primary` and `core.colors.ally_secondary`.

Kingdom officers and the master can change diplomacy relationships in the kingdom menu, with command `/k kingdom`, and click on the Golden Sword for Relationships. Then, choose the kingdom to change diplomacy. The kingdom's current status is displayed on the helmet on the left. The 4 relationship options are in the center:
* War - TNT
* Peace - Quartz Pillar
* Trade - Gold Block
* Alliance - Diamond Block

![image](https://github.com/Rumsfield/konquest-doc/assets/13357300/86b7b1e5-a552-4d6b-bf2b-e7929b700336)


