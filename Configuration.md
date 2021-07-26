# Configuration

#### Default config.yml
```yaml
# Do not touch this!
config_version: 2.5

# The plugin you want to use to translate the material's and block's name in message
# Supported plugin: LangUtils, LocaleLib
# Leave empty if you are not going to use any of them
lang_plugin: ''

database:
  # Changing database type requires a server restart
  # Support YAML, SQL, MYSQL, MARIADB, MONGODB
  type: YAML
  # You can ignore the settings for connection if you are using YAML or SQL
  # Feel free to join our discord and ask for help if you have issue
  connection:
    host: 127.0.0.1
    port: 1433
    root: 'hoppersorter'
    username: 'admin'
    password: 'admin'
  options:
    SSL: true
    error_data:
      hopper:
        # If you see an error "Failed to load hopper[<location>]. Reason: The <world> doesn't exist!"
        # That means a hopper located in a world that doesn't exist
        # If you are using player world plugin that the world will not get loaded until player join the server
        # We recommend you use IGNORE for the action
        #
        # IGNORE - the plugin will not do any action to the data
        # DELETE - the plugin will remove the data from database
        invalid_world: IGNORE
        # If you see a error "Failed to load hopper[<location>]. Reason: The block is not a hopper!"
        # This error rarely happen unless the block get modified by other plugin
        # We recommend using DELETE instead of REPLACE in this situation
        #
        # IGNORE - the plugin will not do any action to the data
        # DELETE - the plugin will remove the data from database
        # REPLACE - replace the block back to hopper
        not_hopper: IGNORE
      fuel_chest:
        # If you see an error "Failed to setup fuel chest at <location>. Reason: The <world> doesn't exist!"
        # That means a fuel chest located in a world that doesn't exist
        # If you are using player world plugin that the world will not get loaded until player join the server
        # We recommend you use IGNORE for the action
        #
        # IGNORE - the plugin will not do any action to the data
        # DELETE - the plugin will remove the data from database
        invalid_world: IGNORE
        # If you see an error "Failed to setup fuel chest at <location>. Reason: The block is not a chest!"
        # This error rarely happen unless the block get modified by other plugin
        # We recommend using DELETE instead of REPLACE in this situation
        #
        # IGNORE - the plugin will not do any action to the data
        # DELETE - the plugin will remove the data from database
        # REPLACE - replace the block back to chest
        not_chest: IGNORE
  messages:
    on_loading_data: "&6[Note]\n&rServer is still fetching data from database\nThis might take some minutes"

prefix: '&7[&6HopperSorter&7] '

# Vanilla hopper only can connect from the top but not from the side
# By setting "confusion_hopper" to false, players wont be allowed to place vanilla hoppers beside the hoppersorter to avoid confusion
confusion_hopper: false

hopper:
  # player can upgrade the hopper by using money
  # Note: Requires economy plugin
  upgradable: false

  # Ability for hopper enable state to be overridden by redstone power
  # This is so that you don't always have to go to the hopper GUI
  redstone_override:
    enabled: true
    auto_enable: true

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

  # The hopper keep running even when the owner is not online
  offline_hopper: true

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

  # hopper limit for a chunk.
  chunk_limit: 10

  fuel:
    COAL: 20.0
    COAL_BLOCK: 180.0
    # To add another material just follow this format [material]: [power]
    # REDSTONE: 300.0 (Example)

  # player can't place hoppersorter in the world that listed in blacklist_world
  blacklist_world:
    - world_nether

  # hopper's display name and lore
  hopper_item:
    display_name: '&6HopperSorter'
    # Available placeholder {POWER}
    lore:
      - '&aPower: {POWER}'
      - '&aLevel: {LEVEL}'
      - ' '
      - '&6A helpful hopper that can sort'
      - '&6your items!'

  craft:
    enable: false
    # The power that hopper will have after player craft it
    power: 0.0
    level: 1
    recipe:
      ingredient:
        1:
          key: '$'
          material: "HOPPER"
        2:
          key: '#'
          material: "REDSTONE_BLOCK"
          amount: 1
        3:
          key: '@'
          material: "REDSTONE"
#        To add more, copy and paste and change the key and material
#        4:
#          key: 'A'
#          material: "IRON_BLOCK"
      pattern:
        1: "@#@"
        2: "#$#"
        3: "@#@"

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

fuel_storage:
  require_permission: true

  # Avoid fuel chest being destroy by any explosion such as creeper, tnt, etc.
  anti_explosion:
    # If set to false, the hopper will be dropped by the drop rate it is set below
    enable: true
    # Available range: 0 ~ 1.0
    drop_rate: 0.4

  # Avoid hopper being grieved by enderman.
  anti_enderman_grief: true

  item:
    display_name: '&6Fuel Storage'
    lore:
      - ''

  craft:
    enable: false
    recipe:
      ingredient:
        1:
          key: '$'
          material: "CHEST"
          amount: 1
        2:
          key: '#'
          material: "COAL_BLOCK"
          amount: 1
      pattern:
        1: " # "
        2: "#$#"
        3: " # "

item_suction:
  # If set to true, player is required to have "hoppersorter.hopper.itemsuction" permission
  # to able to enable item suction for their hoppers.
  require_permission: false
  enable: true
  # item suction will auto enable after player place the hopper
  auto_enable: true
  # Hopper will pick up the item around it every X ticks
  tick: 60
  # the default range that hopper can pick the item up
  # default value: 3.0
  range: 3.0
  power_consumption:
    enable: true
    amount: 2.5

  particle:
    enable: true
    color:
      red: 75
      green: 0
      blue: 130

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

# Ignore this if you don't have BentoBox or SuperiorSkyblock2 plugin in your server
island:
  # If set to true, the island members/trusted player on the island have access to all the hoppers on their island
  member_full_access: true
  # The limit of hopper that players can place on each island.
  # You could give the island owner "hoppersorter.island.hopper.limit.{amount}" to override this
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

player:
  # the default hoppersorter limit that each player can put
  # can give player "hoppersorter.limit.{amount}" permission to override this
  # default value: 5, set -1 for unlimited
  max_hopper: 5

  # A limit amount of material that player can set in the hopper
  # Can give player hoppersorter.hopper.material.limit.{amount} permission to override this
  # default value: 3, set -1 for unlimited
  max_material_each_hopper: 3
  # The maximum amount of sub user that player can add per hopper
  # Can give player hoppersorter.hopper.subuser.limit.{amount} permission to override this
  # default value: 3, set -1 for unlimited
  max_subuser: 3
  # The maximum amount of block that player can link per material
  # Can give player hoppersorter.hopper.linkblock.limit.{amount} permission to override this
  # default value: 5, set -1 for unlimited
  max_block: 5
  # The maximum distance between the block and hopper that player can link
  # Can give player hoppersorter.hopper.linkblock.distance.{amount} permission to override this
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
  already_have_fuel_chest: '&6You already have a fuel chest placed some where!'
  # This message will be sent to player when the player reaches the hopper limit
  reached_hopper_limit: '&6You have reached the hopper limit!'
  # This message will be sent to player when the player's hoppersorter reached the material limit
  reached_material_limit: '&6You have reached the material limit!'
  reached_block_limit: '&6You have reached the block limit!'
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
  target_reached_max_hopper: 'The player has reached hopper limit!'
  received_ownership: '{PLAYER} has given you his hoppersorter ownership!'
  change_material: '&6You have changed {OLD_MATERIAL} to {NEW_MATERIAL}.'
  change_material_exists: '&6The material you trying to change to is already existed!'
  # This message will be sent to player when they remove a linked material from their hoppersorter
  remove_material: '&6You have removed {MATERIAL} from the hoppersorter!'
  # This message will be sent to player when the player choose to link the item to storage, aka chest, barrel, shulker box, etc.
  select_storage_block: '&6Please select a chest/barrel/shulkerbox. Shift + Left Click in the air to stop linking'
  # This message will be sent to player when the player choose to link the item to furnace, aka furnace, smoker, etc.
  select_furnace_block: '&6Please select a furnace/smoker. Shift + Left Click in the air to stop linking'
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
  # This message will be sent to player when the player successfully link the material to void
  link_void: '&6You have linked {MATERIAL} to void!'
  change_destination: '&7You''ve changed block that hoppersorter will transfer unsortable item to {BLOCK}!'
  change_destination_void: '&7From now the hoppersorter will throw the unsortable items to void!'
  # This message will be sent to player if player is trying to link the same block again
  already_linked: '&cYou have already linked to this block, please try other block!'
  already_linked_void: '&cYou have already this material to void!'
  # This message will be sent to player if they cancel the link block action
  cancel_link_block: '&6You have cancelled linking new block'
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
  upgrade_hopper: 'You have upgraded you hopper to {LEVEL} level!'
```
