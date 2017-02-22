# Add Furnace

Add a new furnace smelting recipe

## Template
```json
    [
      {
        "command": "add furnace",
        "count": 1,
        "output": ["<modid>:<itemname>",0,"nbt"],
        "input": ["<modid>:<itemname>",0,"nbt"],
        "xp": 0.1
      }  
    ]
```

## Description

* command - (required) this specifies the command "add furnace" 
* count - (optional) default = 1, this is the number each cooking operation returns, usually 1.
* output - (required) this is a list of 1 to 3 elements defining the item to return [item (required),meta (default=0),nbt (default "")]
* input - (required) this is a list of 1 to 3 elements defining the item to cook [item (required),meta (default=0),nbt (default "")]
* xp - (optional) default 0.1, amount of xp each operation gives.

## Example

Cook rotten flesh into 2 leather each.. how cheap

```json
[
  "** rotten flesh to leather **",
  {
    "command": "add furnace",
    "input": [
      "minecraft:rotten_flesh",
      "*"
    ],
    "output": [
      "minecraft:leather",
      0
    ],
    "count": 2,
    "xp": 0.4
  }
]
```