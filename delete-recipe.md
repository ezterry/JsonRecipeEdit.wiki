# Delete Recipe

This command removes a crating recipe from the system, this is done by searching all the recipes matching the test item/meta combination provided.

## Template
```json
    [
      {
        "command": "delete recipe",
        "item": "<modid>:<itemname>",
        "meta": 0
      }  
    ]
```

## Description

* command - (required) this specifies the command "delete recipe" 
* item - (required) this specifies the item whose crafting recipes will be removed example "minecraft:wool"
* meta - (optional) this is either the string "*" to indicate any meta value, or the meta value to match when searching recipes [default=0]

