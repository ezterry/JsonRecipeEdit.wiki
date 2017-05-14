# Actually Additions Add Item to the Ball of Fur

This adds an item to the list of possible returns when a player right clicks a ball of fur.

## Template
```json
    [
      {
        "command": "aa add treasure loot",
        "item": ["<modid>:<itemname>",0],
        "chance": 50,
        "min": 1,
        "max": 64
      }  
    ]
```

## Description

* command - (required) this specifies the command "aa add treasure loot" 
* item - (required) the item to add to the loot set
* chance - (required) the wight/chance this item returns. (its a chance/<sum of all item chances> odds this entry is used.
* min - (optional) the minimum stack size of items to return (default 1)
* max - (optional) the maximum stack size of items to return (default 1)

## Example

Add tinkers slime crystal as a possible returned loot.

```json
[
  {
    "command": "aa add treasure loot",
    "item": ["tconstruct:materials",9],
    "min": 2,
    "max": 10,
    "chance": 22
  }
]
```
