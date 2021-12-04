### Supported custom head plugin
*  HeadDatabase



***

### Above 1.12

If your server is running on above 1.12 (1.12 to latest version). You have 4 ways to add custom head into GUI!
* [Using player name](#player-name)
* [Using player's uuid](#player-uuid)
* [Using base64](#base64)
* [Using HeadDatabase](#headdatabase-plugin)

#### Player name
Note: replace `<name>` to the player's name. (e.g `player:example_player`)
```yaml
item:
  material: PLAYER_HEAD
  # Add this line if you want to use a custom head
  skull_data: player:<name>
  amount: 1
  display_name: '&6This is a custom head!'
  lore:
    - ''

```

#### Player UUID
Note: replace `<uuid>` to player's uuid. (e.g `player:c2b4ffee-bddf-47e5-a963-25621c17016a`)
```yaml
item:
  material: PLAYER_HEAD
  # Add this line if you want to use a custom head
  skull_data: player:<uuid>
  amount: 1
  display_name: '&6This is a custom head!'
  lore:
    - ''

```

#### Base64
Note: replace `<value>` to base64. (e.g `base64:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZjBmMzM0YTlmMDU3NjA4YTQ3ZDM1MTVkOTZkYTA5YjUzYmJmYTM2YjdjYTM0MWI5NDgzY2Y1NzIwZGZiYjllOSJ9fX0=`)
```yaml
item:
  material: PLAYER_HEAD
  # Add this line if you want to use a custom head
  skull_data: base64:<value>
  amount: 1
  display_name: '&6This is a custom head!'
  lore:
    - ''

```

#### HeadDatabase plugin
Note: replace `<value>` to the head id. (e.g `headdatabase:48535`)
```yaml
item:
  material: PLAYER_HEAD
  # Add this line if you want to use a custom head
  skull_data: headdatabase:<value>
  amount: 1
  display_name: '&6This is a custom head!'
  lore:
    - ''

```

***

### Below 1.12

If your server is running on below 1.12 (1.8 to 1.11). You have 3 ways to add custom head into GUI!
* [Using player name](#player-name-1)
* [Using base64](#base64-1)
* [Using HeadDatabase](#headdatabase-plugin-1)

#### Player name
Note: replace `<name>` to the player's name. (e.g `player:example_player`)
```yaml
item:
  material: SKULL_ITEM
  # Make sure the number for data is '3'!
  data: 3 
  # Add this line if you want to use a custom head
  skull_data: player:<name>
  amount: 1
  display_name: '&6This is a custom head!'
  lore:
    - ''

```

#### Base64
Note: replace `<value>` to base64. (e.g `base64:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZjBmMzM0YTlmMDU3NjA4YTQ3ZDM1MTVkOTZkYTA5YjUzYmJmYTM2YjdjYTM0MWI5NDgzY2Y1NzIwZGZiYjllOSJ9fX0=`)
```yaml
item:
  material: SKULL_ITEM
  # Make sure the number for data is '3'!
  data: 3
  # Add this line if you want to use a custom head
  skull_data: base64:<value>
  amount: 1
  display_name: '&6This is a custom head!'
  lore:
    - ''

```

#### HeadDatabase plugin
Note: replace `<value>` to the head id. (e.g `headdatabase:48535`)
```yaml
item:
  material: SKULL_ITEM
  # Make sure the number for data is '3'!
  data: 3
  # Add this line if you want to use a custom head
  skull_data: headdatabase:<value>
  amount: 1
  display_name: '&6This is a custom head!'
  lore:
    - ''

```