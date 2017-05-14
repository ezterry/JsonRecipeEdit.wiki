# Actually Additions Remove Item from the Ball of Fur

This removes an item from being a possible return when a player right clicks a ball of fur.

## Template
```json
    [
      {
        "command": "aa remove ball of fur",
        "item": ["<modid>:<itemname>",0]
      }  
    ]
```

## Description

* command - (required) this specifies the command "aa remove ball of fur" 
* item - (required) the item to remove from the loot set

## Example

Remove gravel from the possible items the ball of fur returns

```json
[
  {
    "command": "aa remove ball of fur",
    "item": ["minecraft:gravel"]
  }
]
```
