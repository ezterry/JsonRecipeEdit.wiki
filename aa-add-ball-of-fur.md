# Actually Additions Remove Item from the Ball of Fur

This removes an item from being a possible return when a player right clicks a ball of fur.

## Template
```json
    [
      {
        "command": "aa add ball of fur",
        "item": ["<modid>:<itemname>",0],
        "count": 1,
        "chance": 50
      }  
    ]
```

## Description

* command - (required) this specifies the command "aa add ball of fur" 
* item - (required) the item to add to the loot set
* count - (optional) the stack size to return (default 1)
* chance - (required) the wight/chance this item returns. (its a chance/<sum of all item chances> odds this entry is used.

## Example

Add tinkers construct Cobalt and Ardite to the ball of fur.

```json
[
  {
    "command": "aa add ball of fur",
    "item": ["tconstruct:ingots",0],
    "chance": 5
  },
  {
    "command": "aa add ball of fur",
    "item": ["tconstruct:ingots",1],
    "chance": 5
  }
]
```
