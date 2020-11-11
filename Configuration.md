# Configuration

* Configuration
  * [Hopper](#hopper)
  * [Particle](#particle)
  * [Smelt](#smelt)


### Default config.yml
```yaml
# Do not touch this!
config_version: 1.10

database:
  # Changing database type requires a server restart
  # Support YAML, SQL, MYSQL, MARIADB, MONGODB
  type: YAML
  # You can ignore the settings below if you are using YAML or SQL
  # Feel free to join our discord and ask for help if you meet some problems
  connection:
    host: 127.0.0.1
    port: 1433
    root: 'hoppersorter'
    username: 'admin'
    password: 'admin'
  options:
    SSL: true
  messages:
    on_loading_data: "&6[Note]\n&rServer is still fetching data from database\nThis might take some minutes"

prefix: '&7[&6HopperSorter&7] '

# Vanilla hopper only can connect from the top but not from the side
# By setting "confusion_hopper" to false, players wont be allowed to place vanilla hoppers beside the hoppersorter to avoid confusion
confusion_hopper: false
# By setting "confusion_rail" to faflse, players wont be allowed to place rail on the hoppersorter
confusion_rail: false

hopper:
  # Avoid hopper being destroy by any explosion such as creeper, tnt, etc.
  anti_explosion:
    # If set to false, the hopper will be dropped by the drop rate it is set below
    enable: true
    # Available range: 0 ~ 1.0
    drop_rate: 0.4
  # Avoid hopper being grieved by enderman.
  anti_enderman_grief: true

  # The hoppersorter will be automatically enabled after placing by setting this to true
  auto_enable: false

  # max power for each hoppersorter's hopper
  # set -1 for unlimited
  max_power: 300

  # the power it take to transfer 1 item amount
  transfer_item_cost: 0.2

  # the speed of the hoppersorter transfer item to another chest
  # 20 ticks = 1 second
  # default value 8 ticks
  transfer_item_tick: 8

  # the amount of the item that will be transferred
  # max value: 64
  transfer_item_amount: 3

  # Once the hopper can't transfer any item (either linked block is full or missing), it will check every X seconds if it is able to transfer item again
  check_interval: 10

  fuel:
    material: COAL
    # 1 amount of the material recharge 20 power to the hopper
    power_charge: 20

  # The hopper keep running even when the owner is not online
  offline_hopper: true

  # Warning, do not open this unless you are sure this is needed.
  # This might cause the server have a big tps drop due to loading a block from a unloaded chunk!
  load_unloaded_chunk:
    # Keep hopper running even thought the hopper is in an unloaded chunk
    hopper: false
    # Hopper still can transfer item to the linked block that's in unloaded chunk
    block: false

  # hopper's display name and lore
  hopper_item:
    display_name: '&6HopperSorter'
    # Available placeholder {POWER}
    lore:
      - '&aPower: {POWER}'
      - ' '
      - '&6A helpful hopper that can sort'
      - '&6your items!'
  # player can't place hoppersorter in the world that listed in blacklist_world
  blacklist_world:
    - world_nether

  # hopper limit for a chunk. This is prevent timed-out chunk happen, which mean player will disconnect from the server if a chunk have too many ohoppersorter
  # from i tested, if a chunk have around 200 hoppers, player will not receive packet from the server and caused timed out error.
  chunk_limit: 10

# Ignore this if you don't have BentoBox or SuperiorSkyblock2 plugin in your server
island:
  # If set to true, the island members/trusted player on the island have access to all the hoppers on their island
  member_full_access: true
  # The limit of hopper that players can place on each island.
  # You could give the island owner "hoppersorter.island.hopper.limit.{amount}" to bypass this
  # set -1 for unlimited
  hopper_limit: 10
  # plugin will not calculate the hopper amount when player place the hopper in the world that is listed below
  # If your server have skyblock plugin, make sure to list all the worlds except for island world into the list
  ignored_world:
    - world
    - world_nether
    - world_end

# Ignore this if you don't have Lands Plugin in your server
lands:
  # If set to true, the trusted players on the land have access to all the hoppers on their land
  trusted_player_full_access: true

fuel_storage:
  require_permission: true
  item:
    display_name: '&6Fuel Storage'
    lore:
      - ''

particles:
  linked_block:
    # the tick that spawn the next particle (based on ticks, 20 ticks = 1 second)
    interval: 20
    # there will be a line particle linked from hopper to the linked block
    line:
      enable: true
      # the line particle will be only shown if the distance between 2 blocks are bigger then the value
      min_distance: 5
      # the line particle wont be shown if the distance between 2 blocks are bigger than the value
      max_distance: 25
      color:
        normal:
          red: 1
          green: 255
          blue: 1
        missing:
          red: 255
          green: 1
          blue: 1
    cube:
      enable: true
      color:
        normal:
          red: 1
          green: 255
          blue: 1
        missing:
          red: 255
          green: 1
          blue: 1
  hopper:
    enable: true

link_block:
  # allow player to link to a block that is not in the same world with the hopper
  allow_different_world: false
  # player can't link the block that listed in blacklist_block
  blacklist_block:
    - HOPPER

  # player can't link block in the world that listed in blacklist_world
  blacklist_world:
    - world_nether
    - world_end


smelt:
  enable: true

  # player require 'hoppersorter.hopper.smelt' for the hopper able to smelt item
  require_permission: true

  # Format {BLOCK}.{seconds}
  durations:
    # will use this value if the item doesn't being listed
    default: 1
    list:
      - SAND.1
      - IRON_ORE.5
    #- GOLD_ORE.10

  consumption:
    # power take for each smelt
    power: 0.25

    # Mods
    # DISABLED = don't charge balance
    # ENABLED = charge n amount of balance per 1 ore
    # Requires Vault and an Economy plugin (e.g EssentialsX )
    economy:
      # false = don't charge balance
      # true = charge X amount of balance per smelt
      enable: true
      price: 100.0

player:
  # the default hoppersorter limit that each player can put
  # can use hoppersorter.limit.{amount} to bypass this
  # default value: 5, set -1 for unlimited
  max_hopper: 5

  # A limit amount of material that player can set in the hopper
  # Can use hoppersorter.hopper.material.limit.{amount} to bypass this
  # default value: 3, set -1 for unlimited
  max_material_each_hopper: 3
  # The maximum amount of sub user that player can add per hopper
  # Can use hoppersorter.hopper.subuser.limit.{amount} to bypass this
  # default value: 3, set -1 for unlimited
  max_subuser: 3
  # The maximum amount of block that player can link per material
  # Can use hoppersorter.hopper.linkblock.limit.{amount} to bypass this
  # default value: 5, set -1 for unlimited
  max_block: 5
  # The maximum distance between the block and hopper that player can link
  # Can use hoppersorter.hopper.linkblock.distance.{amount} to bypass this
  # default value: 15, set -1 for unlimited
  max_distance: 15

messages:
  message_with_prefix: true
  no_permission: '&4You don''t have permission to do this!'
  hard_locked: '&cThe hopper has been hard locked. Reason: {REASON}'
  # This message will be sent to player when the hopper amount in the chunk is reached limit
  reached_chunk_limit: '&cCurrent chunk has reached the limit hopper amount!'
  # This message will be sent to player when the plugin is reading the chunk ( calculating hopper amount )
  reading_chunk: '&cCurrent chunk is being reading, please wait for a moment'
  # This message will be sent to player when the player trying to transfer ownership / add an subuser that is not online in the server
  player_not_online: '&c{PLAYER} is not online!'
  # This message will be sent to player when the player reaches the hopper limit
  reached_hopper_limit: '&6You have reached the hopper limit!'
  # This message will be sent to player when the player's hoppersorter reached the material limit
  reached_material_limit: '&6You have reached the material limit!'
  # This message will be sent to player when the player is tryign to put hoppersorter in a blacklisted world
  hopper_blacklisted_world: '&6You can''t place hoppersorter in this world!'
  # This message will be sent to player when the hoppersorter doesn't belong to the player
  not_hopper_owner: '&cYou don''t own this hopper!'
  give_hopper: '&6You have given a hoppersorter to {PLAYER}'
  receive_hopper: '&6You''ve received a hoppersorter from {PLAYER}'
  # This message will be sent to player when they remove their hoppersorter
  remove_hopper: '&6You have removed the hoppersorter!'
  # This message will be sent to player when they want to transfer their hopper ownership to other ppl
  transfer_ownership: '&6Please type a username in the chat. Type ''/cancel'' to cancel this action'
  # This message will be sent to player when they trying to transfer ownership to themself
  transfer_ownership_ownself: '&cYou can''t transfer the ownership to yourself!'
  # This message will be sent to player when they successfully transfer ownership to other player
  transfer_ownership_succeed: '&aYou have transferred ownership to {PLAYER}.'
  change_material: '&6You have changed {OLD_MATERIAL} to {NEW_MATERIAL}.'
  change_material_exists: '&6The material you trying to change to is already existed!'
  # This message will be sent to player when they remove a linked material from their hoppersorter
  remove_material: '&6You have removed {MATERIAL} from the hoppersorter!'
  # This message will be sent to player when the player choose to link the item to storage, aka chest, barrel, shulker box, etc.
  select_storage_block: '&6Please select a chest/barrel/shulkerbox'
  # This message will be sent to player when the player choose to link the item to furnace, aka furnace, smoker, etc.
  select_furnace_block: '&6Please select a furnace/smoker'
  # This message will be sent to player when the player is trying to link a block that is not in the same world with the hopper
  link_block_different_world: '&cYou can''t link to a block that is not in the same world with the hopper!'
  # This message will be sent to player when the player is tyring to link a block that is blacklisted (for example if shulker box is blacklsited, player can't link material to it)
  link_block_blacklisted: '&cYou can''t link to this block!'
  # This message will be sent to player when the player is trying to link a block that is in blacklisted world
  link_block_blacklisted_world: '&cYou can''t link block in this world!'
  # This message will be sent to player when the player is trying to link the material to hoppersorter
  link_to_hoppersorter: '&cYou can''t link to hoppersorter!'
  # This message will be sent to player when the player successfully link the material to a block
  link_block: '&6You have linked {MATERIAL} to {BLOCK}!'
  # This message will be sent to player if player is trying to link the same block again
  already_linked: '&cYou have already linked to this block, please try other block!'
  # This message will be sent to player if they cancel the link block action
  cancel_link_block: '&6You have cancelled linking new block'
  # This message will be sent to player if they choose to link to storage (chest, barrel, shulker box, etc)
  link_storage: '&Available blocks: chest, barrel, shulker box'
  # This message will be sent to player if they chosoe to link to furnace (furnace, smoker, etc)
  link_furnace: '&Available blocks: furnace, smoker'
  #This message will be sent to player if they trying to link a block that the distance between block and hopper are bigger than the default/permission that player have
  link_reached_max_distance: '&cYou can''t link more than {DISTANCE} block away!'
  # This message will be sent to player when the player want to add a new sub user
  add_user: '&6Please type a name in chat that you would like to add! Type ''/cancel'' to cancel this action'
  # This message will be sent to player when the player is trying to add themselves
  add_user_ownself: 'You can''t add yourself!'
  # This message will be sent to player when the player successfully add a sub user to the hoppersorter
  added_user: '&6You have given access to {PLAYER}!'
  # This message will be sent to player if the person that the player want to add is already have access to the hoppersorter
  already_added_user: '&6{PLAYER} is already added to the hopper!'
  # This message will be sent to player who have just get added to a hoppersorter
  get_hopper_access: '&a{PLAYER} has given you access to their hopper!'
  # This message will be sent to player when the player remove a sub user from hoppersorter
  remove_user: '&6You have removed {PLAYER}''s from the hoppersorter!'
  # This message will be sent to the player who get removed from a hoppersorter
  lost_hopper_access: '&c{PLAYER} has removed your access from the hopper!'
  # This message will be sent to player when the player cancel transferring ownership or adding sub user
  action_cancelled: '&6Cancelled action.'
  # This message will be sent to player when the player is trying to link to a block in an island that doesn't belong to him
  link_block_in_other_island: 'You can''t link block in other player''s island!'
  # This message will be sent to player when the island has reached the max amount of hoppersorter that set in config.yml
  island_reached_max_hopper: 'Your island has reached the max amount of hoppersorter!'
  # This message will be sent to player when the player is trying to link to a block in land that he doesn't have access
  link_block_in_other_land: 'You can''t link block in other player''s land!'
```


# Database
 
Click [here](Database)


# Hopper

####anti_explosion:

`enable`

If set to true, hopper won't get destroyed by any explosion

Default: true

`drop_rate`

(Only work if disable anti_explosion)

The hopper will be dropped by the drop rate it is set below. 

####anti_enderman_grief

Set to true to avoid hopper being grieved by enderman

Default: true

####auto_enable

The hoppersorter will be automatically enabled after placing by setting this to true

Default: true

#### max_power 
Set to `-1` for unlimited power.

Default: `300.0`

#### transfer_item_cost
The power that will be taken while transferring item.

Default value: 0.2

#### transfer_item_tick
The speed that hopper will transfer the item.

Default: 8 (ticks)

#### transfer_item_amount
The amount of the item will get transferred every time.

####check_interval

Once the hopper can't transfer any item (either linked block is full or missing), it will check every X seconds if it is able to transfer item again

Default: 10

#### fuel

`material`

The material that player use to recharge the power.

Default: COAL

`power_charge`

The amount the of the power will get recharged after player using the fuel.

#### offline_hopper
Hopper willstill sort item if the hopper owner is offline

Default: true

#### load_unloaded_chunk
`hopper`

Allow hopper run even it is in an unloaded chunk.
```diff
- This will cause lag!
```
Default: false

`block`

Allow hopper to transfer the item to the block that is in an unloaded chunk.
```diff
- This will cause lag!
```
Default: false

#### blacklist_world
The world that player cannot place the hoppersorter.

Default: [world_nether]

#### chunk_limit
The maximum amount of hoppersorter can be placed in a chunk

Default: 10

# Fuel Storage

#### require_permission
If player requires permission `hoppersorter.fuelstorage` to be able to put fuel storage.

Default: true

# Particles
This particle is for showing the blocks that hopper linked.

#### interval
The speed that the particle will be spawned again. Using `ticks` as format (20 ticks = 1 second)

Default: 20

#### line
A line particle from hopper to the block.

`min_distance`

The particle will not be spawned if the distance between hopper and block is less than the value.

Default: 5

`max_distance`

The particle will not be spawned if the distance between hopper and block is bigger than the value.

Default: 25

# Link Block

### blacklist_block
Player cannot link to the block that is blacklisted.

Default: [HOPPER]

### blacklist_world
Player cannot link to the block that is in blacklisted world.

Default: [world_nether, world_end]

# Smelt

### enable
Set to true to allow player to use the smelt feature.

Default: true

### require_permission
If player requires permission `hoppersorter.smelt` to able to use smelt feature.

Default: true

### durations

`default`

The default time for smelting an item. Using `second` as format.

Default: 1

`list`

Format: `[MATERIAL].[TIME]`

Using default setting as example, sand will take 1 second to smelt, iron_ore will take 5 second to smelt before transferring to the block that is linked to.

Default: [SAND.1, IRON_ORE.5]

### consumption

`power`

the power that will be taken while smelting an item

Default: 0.25

`economy`

Requires an economy plugin and [Vault](https://dev.bukkit.org/projects/vault).

Plugin will automatic set to false if the server does not have any economy plugin.

# Player

### max_hopper
The default max amount of the hoppers that player can put.

Give `hoppersorter.hopper.limit.{amount}` permission to player to override this.

Default: 5

### max_material_each_hopper
The default max amount of material that player can link for each hopper

Give `hoppersorter.hopper.material.limit.{amount}` permission to player to override this.

Default: 3

### max_subuser
The default max amount of sub user that player can add for each hopper.

Give `hoppersorter.hopper.subuser.limit.{amount}` permission to player to override this.

Default: 3

### max_block
The default max amount of the block that player can link for each material.

Give `hoppersorter.hopper.linkblock.limit.{amount}` permission to player to override this.

Default: 5

### max_distance
The default max distance between hopper and block that player can link.

Give `hoppersorter.hopper.linkblock.distance.{distance}` permission to player to override this.

Default: 10

# Multiple Workers

### enable
Plugin will generate more worker to handle the hopper if set to true.

Default: true

### worker_size

The maximum amount of the worker that plugin will generate.

Set `-1` for unlimited

Default: -1

### hopper_per_worker
The maximum amount of hopper that each worker will handle. If reached max, plugin will generate a new worker, depend on `worker_size`.

Default: 50

### remove_error_worker
Plugin will dispose the worker that has error occur, but error is rarely(nearly impossible) happen.

Default: true

### remove_completed_hopper
Plugin will remove completed hopper from the worker.

If set to `false`, the hopper will get kept inside the worker.

Default: true

### remove_completed_worker
Plugin will remove the worker that has completed its work.

If set to `false`, the worker will get kept.

Default: true

