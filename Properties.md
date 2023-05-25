# Konquest Property Flags
Some territories and all kingdoms have their own properties that control gameplay mechanics. All property flags are managed using the command **/k admin flag**. See the command usage on the [commands page](https://github.com/Rumsfield/konquest-doc/wiki/Commands#k-admin-flag-name-flag-value).

The following flag-holders have property flags:
* Kingdoms
* Towns & Capitals
* Ruins
* Sanctuaries

## Default Properties
When a new flag-holder is created in-game, it gets its default property flag values from the `properties.yml` file in the server's `plugins/Konquest` folder. So, for example, if you want all new towns to allow monster mobs to spawn, change `properties.towns.mobs: true` in `properties.yml`.

See the [configuration page](https://github.com/Rumsfield/konquest-doc/wiki/Configuration#propertiesyml) for what the contents of `properties.yml` looks like.

## All Properties
Here are all of the available property flags in Konquest.

### Property Flags for all territories
| Flag Name | Description |
| --- | --- |
TRAVEL	|		Allow travel to this territory.
PVP	|		Allow player damage inside of the claimed land.
PVE	|		Allow entity damage inside of the claimed land.
BUILD	|		Allow block edits inside of the claimed land.
USE	|		Allow using blocks inside of the claimed land.
CHEST	|		Allow using containers inside of the claimed land.
MOBS	|		Allow mobs to spawn inside of the claimed land.
PORTALS	|		Allow players to use portals within the territory.
ENTER	|		Allow players to enter the claimed land of the territory.
EXIT	|		Allow players to exit the claimed land of the territory.

### Property Flags only for towns & capitals
| Flag Name | Description |
| --- | --- |
CAPTURE	|		Allow this town to be captured.
CLAIM	|		Allow players to claim land.
UNCLAIM	|		Allow players to unclaim land.
UPGRADE	|		Allow players to upgrade this town.
PLOTS	|		Allow players to set town plots.

### Property Flags only for kingdoms
| Flag Name | Description |
| --- | --- |
PEACEFUL	|	Make this kingdom only peaceful so that its towns/capital cannot be attacked, and its members cannot attack other kingdoms.
GOLEMS		|	Enable iron golems to attack enemies.