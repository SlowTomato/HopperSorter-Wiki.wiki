## Introduction
As you can see there's a `permissions.yml` in the Hoppersorter folder. If you are not using [LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/), you are required to edit this file in order to make your custom value (that is used in permission) to work.

## Getting started
This is the default `permissions.yml` you can find from the plugin folder.

<details>
  <summary>permissions.yml</summary>

```yml
config_version: 1.0

permissions:
  hoppersorter.hopper.limit:
    - 5
    - 10
    - 20
    - 30
    - 50

  hoppersorter.hopper.power:
    - 2000
    - 3000
    - 4000
    - 5000

  hoppersorter.hopper.transfer.speed:
    - 5
    - 10
    - 20
    - 40
    - 60

  hoppersorter.hopper.transfer.amount:
    - 3
    - 4
    - 5
    - 6

  hoppersorter.hopper.material.limit:
    - 4
    - 5
    - 6
    - 7

  hoppersorter.hopper.linkblock.limit:
    - 4
    - 5
    - 6
    - 7

  hoppersorter.hopper.linkblock.distance:
    - 15
    - 20
    - 30

  hoppersorter.hopper.itemsuction.range:
    - 5
    - 10
    - 15
    - 20

  hoppersorter.hopper.itemsuction.speed:
    - 5
    - 10
    - 20
    - 40
    - 60

  hoppersorter.hopper.itemsuction.amount:
    - 1
    - 2
    - 3
   ```
</details>

if you want your custom value (e.g `hoppersorter.hopper.limit.2000`) you have to add the value into this file.

```yml
  hoppersorter.hopper.limit:
    - 5
    - 10
    - 20
    - 30
    - 50
    - 2000 # <-- here
```
After that, you have to reload the file `/hoppersorter reload`. Then that's all! `hoppersorter.hopper.limit.2000` will be working now!

