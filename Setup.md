# Konquest Setup Guide
This page outlines the steps necessary to use Konquest on a Spigot or Paper server. You should have completed the first-time installation steps on the [Home](https://github.com/Rumsfield/konquest-doc/wiki#first-time-installation) page, and included Vault and your desired economy plugin on your server. This guide will continue assuming the default core.yml and upgrades.yml configuration files.

The overall steps for setup are:
1. Create a kingdom
2. Claim land for the kingdom capital
3. Build a monument structure within the capital
4. Create the monument template
5. Save & repeat for all desired kingdoms

### Allowed worlds
By default, all worlds are allowed to have kingdoms except for those worlds listed in the world blacklist. This list is specified in the [core.yml](https://github.com/Rumsfield/konquest-doc/wiki/Configuration#coreyml) config option `core.world_blacklist`. When `core.world_blacklist_reverse` is set to **false**, world names in the list cannot contain kingdoms or towns. Else, if `core.world_blacklist_reverse` is **true**, then only the world names in the list can contain kingdoms and towns.
```
core:
  world_blacklist:
  - world_nether
  - world_the_end
  - example_world_name
  world_blacklist_reverse: false
```

## 1 Create a Kingdom
* Join the server and op yourself, or give yourself the `konquest.command.admin` permission, then go to a suitable location to place the kingdom capital.
* Stand at the spot where you want the kingdom capital to be centered, and type **/k admin makekingdom (name)**.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_1_create_kingdom.png)
* The chunk you're standing in should be claimed for the new kingdom's capital, and you should see particles on the ground showing where the border is.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_1_border.png)
* In order to ignore capital protections, type **/k admin bypass**. Admin bypass mode lets you ignore all konquest protections. When you're finished setting up, type this command again to disable it.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_1_bypass.png)

## 2 Claim Capital Land
* While standing in the single claimed chunk, type **/k map** to view the text map of your surrounding chunks. You are the arrow in the center, and if you're a barbarian like in the example image, the territory will appear red as an enemy.

![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/k_map_result_1.PNG)
* Next, type **/k admin claim radius (value)** to claim an area of land around your current location.

![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/k_admin_claim_radius_4_result.PNG)
* Use the map command again to see the increase in claimed area.

![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/k_map_result_2.PNG)

## 3 Build a Monument Structure
* Find an area within the capital to create a 16x16 block plot of land. This will be the base for the monument structure. It does not need to be aligned with chunk boundaries.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_3_plot.png)
* Build the monument structure on the plot. It must contain at least 12 obsidian blocks, and may optionally include single-chests. See the [Monument Template](https://github.com/Rumsfield/konquest-doc/wiki/Monument-Templates) guide for more details and tips. Some guidelines for building monuments:
  * Separate the spawn area from the critical block area. Players will teleport into the monument when there's a raid, and you don't want defenders spawning on top of attackers trying to break the critical blocks. Either split the area in half, like in the example image, or build multiple levels with the spawn area above the critical block area.
  * Provide multiple entry points to the critical block area. You don't want to make it too difficult for the attackers.
  * Keep in mind that attackers can break any monument block, but defenders cannot. Neither group can place blocks.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_3_structure.png)
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_3_structure_spawn.png)
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_3_structure_criticals.png)
* In the example images, the structure uses half of the area for the spawn (bedrock block) and includes a single-chest as a [loot chest](https://github.com/Rumsfield/konquest-doc/wiki/Loot-Table). Inside of the structure in the other half of the plot are 12 critical (obsidian) blocks.

## 4 Create a Monument Template
* Once the structure is built, place a block in an upper corner of the plot. This will be used to help define the template region.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_4_corner_block.png)
* Type **/k admin monument (name) create** to begin creating the monument template.

![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/k_admin_monument_TestKingdom_create_result.PNG)
* Click on the lower corner opposite of the upper corner block. Particles will display the cuboid region based on your movement. They are colored orange when a dimension is too short, and red when too long. Green means just right.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_4_region_select.png)
* Move to the upper corner block and look at it. The particles should turn green.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_4_region_green.png)
* If the particles are not green, then click on air to cancel and re-adjust the upper corner block.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_4_region_red.png)
* When the particles are green, click on the upper corner block. The particles should now be stuck in place.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_4_region_done.png)
* Click on the block for the travel/spawn point of the monument. In the example image, the bedrock block in the grass is the travel point.
![](https://github.com/Rumsfield/konquest-doc/blob/main/img/setup_guide/step_4_success.png)
* After successfully creating the monument template, remove the upper corner block. Whatever is inside of the green particle region will be copied into every town of this kingdom!
* You may edit the blocks within the monument template region if you want to change the monument, without re-creating the region. All town monuments will update to the current monument template after a server re-start. Only re-create the region if you need to change its height for a taller monument, or if you move the physical location of the monument template structure within the capital.

## 5 Save & Repeat
* After successfully creating a new monument template, save to file by typing **/k admin save**. Players may now join this kingdom and settle towns.
* To double-check a monument template location, type **/k admin monument (name) show** to display the particle box around a valid template for a short duration of time.
* Build any other structures within the kingdom capital that you like! It is basically a spawn area for the kingdom members. Set the capital spawn point by standing at the desired location and type **/k admin settravel**.
* Repeat these steps for ever kingdom you want to include in your server. Kingdoms can each have unique monument templates.