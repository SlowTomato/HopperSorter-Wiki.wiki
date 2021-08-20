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