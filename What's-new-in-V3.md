### Beta version of v3 is available for download on the [Discord](https://discord.com/invite/FJ5Q4uN) server once you have verified as a buyer

# What's new in v3?

## Custom Item Filtering

v3 is capable of filtering custom item now! (Assuming the named iron ingot is a custom item)

<img src="https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/d373e67d-9a6e-4740-9ce2-0b1a5d6082e4" width="500" />
<br />

A more powerful Item Filtering is coming soon as well!

<img src="https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/6aefe91e-7119-4c00-aa1d-a2718a894d25" width="500" />
<br>

## Improved particle system

You can now enable particle for a specific linked block.

<img src="https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/01842280-a2c6-4440-b62c-02b75aa6887f" width="500" />
<br />

Particle color changes according to the state of the hopper (enabled/disabled/out of power) <br>
<img src="https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/70de0e03-f253-4daa-acab-f48f415bcf64" width="500" />

You can also keep the particle enabled while linking block, providing better visualization on which block is already linked
![](https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/32f35772-390c-49b9-b87e-13147eedfd36)

https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/32f35772-390c-49b9-b87e-13147eedfd36

## Block Reordering & Naming

Having hard time remembering what the linked block is used for? Give it a name!

<img src="https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/affeb1a4-a38e-4242-b354-38b51a2b292b" width="500" />
<br>

You can also reorder the block

<img src="https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/d9e38e90-6526-4f9a-bef8-49335e5616f6" width="500" />
<br />

## Item filter for Item Suction

Item filtering system is added to the item suction in v3! It provides three different mode of filtering:

| Mode | Functionality
|---|---|
Whitelist|Only picks up the items that are listed in the item filtering|
Blacklist|Ignore the items that are listed in the item filtering|
None|Pick up every items from the groun|

<img src="https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/63ca4af7-f4e7-42aa-928a-bb1fe502f193" width="500" />

## Transfer Mode
In v2, the hopper will transfer the item to the block in sequence order (left to right). In v3, we have added a new transfer mode allowing the hopper to transfer the item evenly to all the linked block, which is useful for making a auto furnace system, we believe :)

| Mode | Functionality
|---|---|
Priority|Follow the order of the block and transfer the item to the block from left to right|
Average|Move to next block after each transfer.

**Transfer by priority**

<img src="https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/60ce7f37-7cb0-4a72-b609-feaec3485c4d" width="500" />

**Transfer Evenly**

<img src="https://github.com/SlowTomato/HopperSorter-Wiki/assets/41326473/c29fdaf7-c3be-4b73-aa16-cc3434d70bf9" width="500" />

## Fuel Storage Rework

- Player are allowed to place more than one fuel storage now. 
- Player has to link the hopper to the fuel storage in order to automatically refill the power
- New permission are added for the fuel storage 

| Permission | Info |
|----|----|
hoppersorter.fuelstorage.limit.`<amount>`| The max amount of fuel storage a player can place|
hoppersorter.fuelstorage.distance.`<amount>`| The max distance of fuel storage the hopper can link to|

## Others

- Added support for DisplayShop
- YAML database is removed, SQLite is the default type of the database
- Code optimization
- `{MATERIAL}` placeholder is temporarily removed
- New placeholder are added for link block message: `{LOCATION_WORLD}`, `{LOCATION_X}`, `{LOCATION_Y}`, `{LOCATION_Z}`
