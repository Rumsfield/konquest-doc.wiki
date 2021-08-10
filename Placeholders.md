# Konquest Placeholders
Konquest acts as a Placeholders Expansion with the [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) plugin. This page lists all available placeholders in Konquest. You must include the PlaceholderAPI plugin JAR in your server's plugins folder to use these placeholders.

Test a placeholder by running command:
```
/papi parse me <placeholder>
```

## Placeholder List

| Placeholder | Description |
| --- | --- |
%konquest_barbarian% | True if player is barbarian, else false
%konquest_chat% | True if player is using global chat, else false
%konquest_claimed% | True if the player's current location is claimed, else false
%konquest_combat% | True if player is combat tagged, else false
%konquest_exile% | Player's exile kingdom name
%konquest_kingdom% | Player's kingdom name
%konquest_land% | Player's current location territory name
%konquest_lordships% | Number of player's lordships
%konquest_residencies% | Number of player's total residencies, including lordships
%konquest_score% | Player's score value
%konquest_territory% | Player's current location territory type [WILD,CAPITAL,TOWN,CAMP,RUIN,NEUTRAL,OTHER]
%konquest_towns_all% | Comma-separated list of all player's town names
%konquest_towns_knight% | Comma-separated list of only player's knight town names
%konquest_towns_lord% | Comma-separated list of only player's lord town names
%konquest_towns_resident% | Comma-separated list of only player's resident town names
