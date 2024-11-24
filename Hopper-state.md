Hopper Status:
- [Disabled](#Disabled)
- [Running](#Running)
- [Idle](#Idle)


## Disabled

The hopper is not activated by player (or by redstone if [redstone activation](https://github.com/SlowTomato/HopperSorter-Wiki/wiki/Redstone-Activation) is enabled).

## Running
The hopper is activated by player (or by redstone if [redstone activation](https://github.com/SlowTomato/HopperSorter-Wiki/wiki/Redstone-Activation) is enabled). It will begin transferring items according to the settings configured by the player.

If no items can be transferred, the hopper will go into [Idle](#Idle) state

## Idle

The hopper was unable to transfer any items during its last attempt due to the following reason:
* The chest is empty.
* The destination chests are unavailable, either because they are full or located in an unloaded chunk.
* The hopper has run out of power.

When the hopper is in the idle state, it will check the inventory based on the interval set in the config (check_interval). If it detects any items that can be transferred, it will return to the working state.