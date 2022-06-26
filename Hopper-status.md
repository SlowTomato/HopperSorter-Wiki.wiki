Hopper Status:
- [Disabled](#Disabled)
- [Idle](#Idle)
- [Working](#Working)


## Disabled

The hopper is not activated by player (or by redstone if [redstone activation](https://github.com/SlowTomato/HopperSorter-Wiki/wiki/Redstone-Activation) is enabled).

## Working
The hopper is activated by player (or by redstone if [redstone activation](https://github.com/SlowTomato/HopperSorter-Wiki/wiki/Redstone-Activation) is enabled). It will start transferring the item based on what player has set.

If none of the item can be transferred, the hopper will go into [Idle](#Idle) status

## Idle

None of the item was able to transfer on the last run. 

Hopper will check the inventory (either the container that is above the hopper, or hopper's inventory if there's no container above the hopper) every **X seconds** based on what you have set for `check_intrerval` in `config.yml`

If hopper detect there are item able to be transferred, it will go into [Working](#Working) status