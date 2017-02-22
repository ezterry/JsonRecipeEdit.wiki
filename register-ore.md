# Register Ore

Add one or more entries to a new or existing ore dictionary entry

## Template
```json
[
  {
    "command": "register ore",
    "name": "oreDictName",
    "items": [
      [
        "<MODID>:<name>",
        0,
        "<nbt>"
      ]
    ]
  }
]
```

## Description
* command - (required) this specifies the command "register ore" 
* name - (required) the ore dictionary name, if it exists the items will be appended, otherwise a new ore dict made
* items - (required) list of one or more items to add to the dictionary:
 * each item is a list of ``[<item name>,[meta],[nbt] ]`` where meta is 0 if omitted, and the string "*" indicates a wildcard.  nbt is "" if omitted, (I'm unsure if the ore dictionary uses nbt)

## Example

Make an ore dictionary entry for undead drops (bones and rotten flesh), then use that to make a mycelium recipe

```json
[
  {
    "command": "register ore",
    "name": "dropsUndead",
    "items": [
      [
        "minecraft:bone",
        0
      ],
      [
        "minecraft:rotten_flesh"
      ]
    ]
  },
  {
    "command": "shaped recipe",
    "ingredients": {
      "u": "dropsUndead",
      "d": [
        "minecraft:dirt",
        0
      ]
    },
    "template": [
      "ud",
      "du"
    ],
    "count": 2,
    "result": [
      "minecraft:mycelium"
    ]
  }
]
```