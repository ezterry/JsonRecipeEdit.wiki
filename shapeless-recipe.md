# Shaped Recipe

This command adds a shapeless crafting recipe

## Template
```json
    [
      {
        "command": "shapeless recipe",
        "ingredients":{
          "<letter a-z>": ["<modid:item>",0],
          "<letter a-z>": "OreDictionaryName"
        },
        "count": 1,
        "result":["<modid:item>",0,""]
      } 
    ]
```

## Description

* command - (required) this specifies the command shaped recipe" 
* ingredients - (required) this is a json object with between 1 and 9 keys (each named by one lower case character a-z example "a", note unlike shaped crafting the letter is ignored). The value of each key is either a string (with the OreDictionary of the item to match) OR a json array with 1 or 2 elements:
 * (required) Item in the format <modid:item> example: minecraft:stone
 * (optional) Meta data either the string "*" as a wildcard or a number of the item meta.
* count - (optional) the number of items each craft returns (default: 1)
* result - (required) this is the item to return count of, and is defined in an array of 1 - 3 items:
 * (required) item in <mod:item> format ie "minecraft:stone"
 * (optional) the meta value of the returned item (default: 0)
 * (optional) a string of the nbt value of the item, remember to escape any quotes. (default: "")

## Examples

Turn wool back to string

```json
[
  {
    "command": "shapeless recipe",
    "ingredients": {
      "a":["minecraft:wool","*"]
    },
    "count": 4,
    "result": ["minecraft:string"]
  }
]
```

Turn 3 bonemeal to a bone

```json
[
  {
    "command": "shapeless recipe",
    "ingredients":{
      "a": ["minecraft:dye",15],
      "b": ["minecraft:dye",15],
      "c": ["minecraft:dye",15]
    },
    "result":["minecraft:bone"]
  }
]
```