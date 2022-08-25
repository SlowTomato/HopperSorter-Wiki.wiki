# Commands/Permissions

### Player Permissions

You can replace the `<value>` to the number you want.

For example `hoppersorter.hopper.limit.5`, the players can only have 5 hopper placed, they are not allowed to place the 6th hopper unless they remove one of their hopper.

`-1` value is allowed in some permissions, it doesn't give any limitation for the player.

For example `hoppersorter.hopper.limit.-1`, the players can place infinity hopper.

Note: If you are not using [LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/), make sure to add the value into `permissions.yml` in order to make them work! To know more about how to work with permissions.yml, check [this](https://github.com/SlowTomato/HopperSorter-Wiki/wiki/Permissions-file)

If player doesn't have these permissions (e.g `hoppersorter.hopper.limit.10`), it will read the value from what you have set in config.yml.

Permissions | Usage |
----------- | ----- |
hoppersorter.hopper.use | Able to use hoppersorter. |
hoppersorter.hopper.place | Able to place hoppersorter. |
hoppersorter.hopper.power.\<value\> | The maximum power that player's hopper can have. <br /> `-1` is allowed for the value. |
hoppersorter.hopper.limit.\<value\> | X amount of the hoppersorter that player can place. <br /> `-1` is allowed for the value. |
hoppersorter.hopper.transfer.speed.\<value\> | The speed for item transferring. <br /> The type of value for here is tick. (20 ticks = 1 second)|
hoppersorter.hopper.transfer.amount.\<value\> | The amount of item the hopper transfers each time.|
hoppersorter.hopper.material.limit.\<value\> | The maximum amount of material that player can link for each hopper. <br /> `-1` is allowed for the value. |
hoppersorter.hopper.linkblock.limit.\<value\> | The maximum amount of block that player can link for each material. <br /> `-1` is allowed for the value. |
hoppersorter.hopper.subusers.limit.\<value\> | The maximum amount of subuser that player can add for each hopper. <br /> `-1` is allowed for the value. |
hoppersorter.hopper.linkblock.distance.\<value\> | The maximun distance from the hopper to the block that player can link. <br /> `-1` is allowed for the value. |
hoppersorter.hopper.smelt | allow to enable smelt for hoppersorter. |
hpppersorter.hopper.smelt.free | Smelting item won't take money. |
hoppersorter.island.hopper.limit.\<value\> | The maximum amount of hopper that can be placed in the island (only works for the owner of the island). <br /> `-1` is allowed for the value. |
hoppersorter.hopper.itemsuction | Allow player to use item suction for their hoppers. |
hoppersorter.hopper.itemsuction.range.\<value\> | The range for the item suction. |
hoppersorter.hopper.itemsuction.speed.\<value\> | The speed for the item suction. <br /> The type of value for here is tick. (20 ticks = 1 second) |
hoppersorter.hopper.itemsuction.amount.\<value\> | The amount of itemstack it will take in each wave. |

### Admin Commands/Permissions
Commands | Permissions | Usage
-------- | ----------- | -----
| - | hoppersorter.admin.command | View all admin commands
/hoppersorter reload | hoppersorter.admin.reload | Reload all the configs
/hoppersorter givehopper [player] [power] [amount] [level] | hoppersorter.admin.hopper | Give a hoppersorter to a player
/hoppersorter givechest [player] | hoppersorter.admin.chest | Give a fuel storage to a player
/hoppersorter lock [player] [type] [reason] | hoppersorter.admin.lock | lock player's hoppers with a given reason.
/hoppersorter unlock [player] | hoppersorter.admin.unlock | Unlock player's hoppers
/hoppersorter stopall | hoppersorter.admin.stopall | Pause all the hoppersorter 
/hoppersorter resume | hoppersorter.admin.resume | Resume all the hoppersorter 
/hoppersorter recalc [*/player] | hoppersorter.admin.recalc | Recalculate the amount of hopper on the island
/hoppersorter info | hoppersorter.admin.info | Show the current amount of hoppersorter are activated in the server
/hoppersorter version | hoppersorter.admin.version | Check the plugin version
| - | hoppersorter.admin.bypass | Have access to all the hopper, also bypass the restriction of not allowed linking block in protected area
