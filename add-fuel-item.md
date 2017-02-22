# Add Fuel Item

Marks an item as being a valid furnace fuel, and provides the number of ticks the fuel can burn for
This function can also be used to extend existing fuels, however it cannot reduce burn time.

## Template
```json
    [
      {
        "command": "add fuel item",
        "item":["<MODID>:<name>",0,"<nbt>"],
        "burntime": 200
      }
    ]
```

## Description
* command - (required) this specifies the command "add fuel item" 
* item - (required) this is the item to return count of, and is defined in an array of 1 - 3 items:
 * (required) item in <mod:item> format ie "minecraft:stone"
 * (optional) the meta value of the returned item (default: 0), to match any state use the string "*"
 * (optional) ignored for furnace fuel
* burntime - (required) number of ticks to burn (200 = one item smelted)

## Example

Polished Granite can be burnt down cooking 1/4 of an item

```json
[
  "burn polished granite",
  {
    "command": "add fuel item",
    "item": [
      "minecraft:stone",
      2
    ],
    "burntime": 50
  }
]
```