# Konquest Integrations
The Konquest plugin optionally integrates with other plugins to offer added features.

## QuickShop
QuickShop is a chest shop plugin which allows players to make customs shops to buy/sell their items for favor. Only the shop owner may access the contents of the associated chest. Konquest can integrate with QuickShop (`core.integration.quickshop`) to offer the following features:
* Players may only create shops within friendly town land. Shops cannot be created in The Wild.
* Players cannot trade with enemy shops.
* Upon town capture, all shops within the town land are removed, leaving behind the chests and items to be taken.

## LuckPerms
LuckPerms is a permissions plugin which can assign players a prefix/suffix based on their assigned permission group. Konquest can integrate with LuckPerms (`core.integration.luckperms`) in order to preserve the formatted prefix/suffix text on player names in the chat feed.