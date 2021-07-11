# Konquest Plugin History
This is the change log for every public release of Konquest.

## 0.4.1
* **Supported Minecraft version(s):** 1.16.4, 1.16.5, 1.17, 1.17.1
* **Supported server(s):** Spigot, Paper
* **Dependencies:** ProtocolLib, Vault, *Economy Provider Plugin*
* **Change Notes:**
  * Updated Spigot API to 1.17.1
  * Added bStats plugin metrics
  * Optimized monument loading
    * Significantly reduced town loading time on startup & reload
    * Town monuments automatically update 5 minutes after kingdom monument template is modified
  * Bug fixes
    * Smallest kingdom EXP boost message no longer displays to players when boost value is 0 in core.yml
    * Added "/k travel wild" auto-complete suggestion for barbarian players
    * Monument travel locations correctly update when kingdom monument template is re-created
    * Fixed language file format of path "protection.notice.raid" to correctly expect 2 "%s" placeholders

## 0.4.0
* **Supported Minecraft version(s):** 1.16.4, 1.16.5, 1.17
* **Supported server(s):** Spigot, Paper
* **Dependencies:** ProtocolLib, Vault, *Economy Provider Plugin*
* **Change Notes:**
  * Added support for Paper/Spigot 1.17
    * **WARNING** Minecraft 1.17 has significantly longer chunk load times, causing Konquest to take longer to load on server start-up. Using Paper is highly recommended to speed up load times.
  * Added dependency on ProtocolLib
  * Added "Ingots" stat support for copper ore
  * Changed town settling to place town base Y level at player's standing position instead of highest block in the chunk
  * Bug fixes
    * Optimized land accounting in memory
    * Fixed town settlement bugs, towns cannot be settled in the Nether or The End due to those unique world properties:
      * Nether ceiling prevents towns from be placed on "highest" chunk level
      * The End void prevents towns from being placed where there is too much "air" below the ground
      * Note that these worlds can still be enabled in core.yml, which allows for /k travel, but settling towns is effectively always disabled.

## 0.3.0
* **Supported Minecraft version(s):** 1.16.5
* **Supported server(s):** Spigot, Paper
* **Dependencies:** Vault, *Economy Provider Plugin*
* **Change Notes:**
  * GUI menu overhaul
    * Added navigation bars and click/open sounds to all GUI menus
    * Added /k info and /k prefix GUI menus
    * Added player head icon skin rendering
  * Multi-world kingdom support
    * Added config option for world blacklist/whitelist
    * Valid worlds can contain kingdom capitals and towns, with per-territory world saved to config data files
  * Bug fixes
    * Fixed Citizens NPCs from causing Null Pointer Exceptions as invalid player objects
    * Fixed /k map command causing TPS lag
    * Optimized town load times on server startup
  * Miscellaneous
    * Config files (config.yml, upgrades.yml) retain previous valid settings when plugin version updates
    * Added english lang file messages

## 0.2.0
* **Supported Minecraft version(s):** 1.16.5
* **Supported server(s):** Spigot, Paper
* **Dependencies:** Vault, *Economy Provider Plugin*
* **Change Notes:**
  * Language file support
    * Default "english.yml" file included
  * MySQL support
    * Choose between SQLite (default) or MySQL
    * Provide database connection info and optional properties
  * Miscellaneous
    * Fixed /reload command from breaking Konquest
    * Added town loading progress percentages to console output on server startup

## 0.1.0
* **Supported Minecraft version(s):** 1.16.5
* **Supported server(s):** Spigot, Paper
* **Dependencies:** Vault, *Economy Provider Plugin*
* **Change Notes:**
  * Initial Release