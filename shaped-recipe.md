# Shaped Recipe

This command adds a shaped crafting recipe

## Template
```json
    [
      {
        "command": "shaped recipe",
        "ingredients":{
          "<letter a-z>": ["<modid:item>",0],
          "<letter a-z>": "OreDictionaryName"
        },
        "mirrored": true,
        "count": 1,
        "template":["<row 1>","[row 2]","[row 3]"],
        "result":["<modid:item>",0,""]
      } 
    ]
```

## Description

* command - (required) this specifies the command shaped recipe" 
* ingredients - (required) this is a json object with between 1 and 9 keys (each named by one lower case character a-z example "a"). The value of each key is either a string (with the OreDictionary of the item to match) OR a json array with 1 or 2 elements:
 * (required) Item in the format <modid:item> example: minecraft:stone
 * (optional) Meta data either the string "*" as a wildcard or a number of the item meta.
* mirrored - (optional) true or false: if the recipe can be mirrored or not (default: true)
* count - (optional) the number of items each craft returns (default: 1)
* template - (required) the crafting template, this must have between 1 and 3 strings of up to 3 characters in length. This represents the crafting grid (each string is a row) and the characters are either ' ' to indicate that crafting slot is empty or the letter used in the ingredients object for the item you want represented in that spot.
* result - (required) this is the item to return count of, and is defined in an array of 1 - 3 items:
 * (required) item in <mod:item> format ie "minecraft:stone"
 * (optional) the meta value of the returned item (default: 0)
 * (optional) a string of the nbt value of the item, remember to escape any quotes. (default: "")

## Example 1

This example creates a new recipe for a skelly spawn egg

recipe is:
```
    [Granite] [Bone] [Diorite]
    [Bone   ] [    ] [Bone   ]
    [Diorite] [Bone] [Granite]
```

```json
[
  {
    "command": "shaped recipe",
    "ingredients":{
      "a": ["minecraft:bone","*"],
      "b": ["minecraft:stone",1],
      "c": ["minecraft:stone",3]
    },
    "mirrored": false,
    "template":["bac","a a","cab"],
    "result":["minecraft:spawn_egg",0,"{EntityTag:{id:\"minecraft:skeleton\"}}"]
  }
]
```

## Example 2:

This example outputs 3 podzol blocks from dirt and any leaves

recipe is:
```
    [leaves] [leaves] [leaves]
    [dirt  ] [dirt  ] [dirt  ]
```

```json
[
  {
    "command": "shaped recipe",
    "ingredients": {
      "t": "treeLeaves",
      "d": ["minecraft:dirt"]
    },
    "template": [
      "ttt",
      "ddd"
    ],
    "count": 3,
    "result": ["minecraft:dirt",2]
  }
]
```

