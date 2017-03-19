# Tool Craftomg

This command adds a special shapeless crafting recipe utilizing a tool, and additional ingredients.
The tool is returned with durability loss, while the rest of the ingredients follow normal crafting rules (buckets will be returned empty, but most items are consumed)

## Template
```json
    [
      {
        "command": "shapeless recipe",
        "tool": ["<modid:item>",0],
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
* tool - (required) the tool to use to conduct the craft this is returned (with durability loss if applicable) after the craft.
* ingredients - (required) this is a json object with between 1 and 9 keys (each named by one lower case character a-z example "a", note unlike shaped crafting the letter is ignored). The value of each key is either a string (with the OreDictionary of the item to match) OR a json array with 1 or 2 elements:
 * (required) Item in the format <modid:item> example: minecraft:stone
 * (optional) Meta data either the string "*" as a wildcard or a number of the item meta.
* count - (optional) the number of items each craft returns (default: 1)
* result - (required) this is the item to return count of, and is defined in an array of 1 - 3 items:
 * (required) item in <mod:item> format ie "minecraft:stone"
 * (optional) the meta value of the returned item (default: 0)
 * (optional) a string of the nbt value of the item, remember to escape any quotes. (default: "")

## Examples

Using an iron axe, convert 2 logs to 16 sticks.  (will use 1 durability of the axe)

```json
[
  {
    "command": "tool crafting",
    "tool": ["minecraft:iron_axe"],
    "ingredients":{
      "a": "logWood",
      "b": "logWood"
    },
    "result":["minecraft:stick"],
    "count": 16
  }
]
```
(In JEI/while crafting this requires the axe, and two logs in the crafting grid)