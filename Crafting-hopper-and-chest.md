## Introduction
The plugin also provide a way for player to craft hopper or the fuel chest. You can find a default recipe that is set in `config.yml`

```yml
hopper:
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
        3:
          key: '@'
          material: "REDSTONE"
      pattern:
        1: "@#@"
        2: "#$#"
        3: "@#@"

fuel_storage:
  craft:
    enable: false
    recipe:
      ingredient:
        1:
          key: '$'
          material: "CHEST"
        2:
          key: '#'
          material: "COAL_BLOCK"
      pattern:
        1: " # "
        2: "#$#"
        3: " # "
```

## Ingredients 

The `key` will be used in the pattern. It ONLY accept 1 character, also make sure there is no ingredients using the same key!

## What is pattern

As you can see there is a section called pattern. To be easier to understand, think that as a crafting table UI, each row takes 3 items. The character (AKA key) will be used to represent the ingredients. For the example shown above, `@` represent redstone, `#` represent redstone block and `$` represent hopper. 

The default recipe that is set in config.yml will be like this

![](https://imgur.com/Fhuadxm.png)

## Adding more ingredients

It is very easy to add more ingredients, all you have to do is copy/paste and change the key. For example

```yml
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
        # New ingredient 
        4:
          key: 'O'
          material: "STONE"

```

Now you can add the new ingredient into the pattern. For example
```yml
      pattern:
        1: "@#@"
        2: "O$O" # <-- 
        3: "@#@"
```
After that, if your server is 1.16 or above, you can update your recipe by using `/hoppersorter reload` command, else you have to restart your server in order to update the recipe.

![](https://imgur.com/i0N83d2.png)

## How to leave an empty slot?

It's very easy if you want empty slot like this 

![](https://imgur.com/QK4galp.png)

All you have to do is put space like this

```yml
      pattern:
        1: " # "
        2: "#$#"
        3: " # "
```


## Recipe error

1. `Symbol does not appear in the shape:64`
    <details>
      <summary>Answer</summary>
      Make sure there's no unused ingredients in your recipe. For example

      ```yml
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
      ```
      
      You have `$`, `#` and `@` registered, but only use `$` and `#`, `@` is unused. This is the reason caused the error. All you have to do is remove the unused ingredient.
    </details>