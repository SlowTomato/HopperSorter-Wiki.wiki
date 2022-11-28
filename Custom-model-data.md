To set a custom model data for a GUI item. You have to add `model_data` in the item section. 

For example:
```yaml
item:
  material: DIAMOND_SWORD
  amount: 1
  # Add this line if you want to set custom model data for the item
  model_data: 0
  display_name: '&6This is a custom head!'
  lore:
    - ''
```