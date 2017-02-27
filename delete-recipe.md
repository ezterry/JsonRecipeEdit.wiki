# Delete Recipe

This command removes a crating recipe from the system, this is done by searching all the recipes matching the test item/meta combination provided.

## Template
```json
    [
      {
        "command": "delete recipe",
        "item": ["<modid>:<itemname>",0],
        "count": -1
      }  
    ]
```

## Description

* command - (required) this specifies the command "delete recipe" 
* item - (required) this is a list of 1 to 3 elements [item (required),meta (default=0),nbt (default "", and ignored for this command)]
* count - (optional) if included and not set to -1: this will additionally filter the item specified, to removing only the crafts that return count items per craft.  (omit to remove all crafts for the item)

## Example

Here we delete all Furnace crafting recipe, so we can re add it with a custom recipe (with stone walls on the sides)

```json
[
  {
    "command": "delete recipe",
    "item": [
      "minecraft:furnace",
      0
    ]
  },
  {
    "command": "shaped recipe",
    "ingredients": {
      "a": "cobblestone",
      "b": [
        "minecraft:cobblestone_wall",
        0
      ]
    },
    "template": [
      "aaa",
      "b b",
      "aaa"
    ],
    "count": 2,
    "result": [
      "minecraft:furnace"
    ]
  }
]
```
