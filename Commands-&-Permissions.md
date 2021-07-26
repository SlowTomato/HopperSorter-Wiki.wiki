# Commands/Permissions

### Player Permissions

Permissions | Usage
----------- | -----
hoppersorter.hopper.place | permission to place hoppersorter
hoppersorter.hopper.limit.{amount} | X amount of the hoppersorter that player can place
hoppersorter.hopper.material.limit.{amount} | A maximum amount of material that player can link for each hopper
hoppersorter.hopper.linkblock.limit.{amount} | A maximum amount of block that player can link for each material
hoppersorter.hopper.subusers.limit.{amount} | A maximum amount of subuser that player can add for each hopper
hoppersorter.hopper.linkblock.distance.{amount} | A maximun distance from the hopper to the block that player can link
hoppersorter.hopper.smelt | have permission to enable smelt for hoppersorter
hpppersorter.hopper.smelt.free | Smelting item won't take money
hoppersorter.island.hopper.limit.{amount} | A maximun amount of hopper that can be placed in the island (only works for island owner)
hoppersorter.hopper.itemsuction | Allow player to use item suction for their hoppers 

### Admin Commands/Permissions
Commands | Permissions | Usage
-------- | ----------- | -----
/hoppersorter reload | hoppersorter.admin.reload | Reload all the configs
/hoppersorter givehopper [player] [power] [amount] [level] | hoppersorter.admin.hopper | Give a hoppersorter to a player
/hoppersorter givechest [player] | hoppersorter.admin.chest | Give a fuel storage to a player
/hoppersorter lock [player] [type] [reason] | hoppersorter.admin.pause | lock player's hoppers with a given reason.
/hoppersorter unlock [player] | hoppersorter.admin.resume | Unlock player's hoppers
/hoppersorter stopall | hoppersorter.admin.pauseall | Pause all the hoppersorter 
/hoppersorter resumeall | hoppersorter.admin.resumeall | Resume all the hoppersorter 
/hoppersorter info | hoppersorter.admin.info | Show the current amount of hoppersorter are activated in the server
/hoppersorter version | hoppersorter.admin.version | Check the plugin version
| - | hoppersorter.admin.bypass | Have access to all hopper and able to link block in other player's island
