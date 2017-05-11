# Tinkers Construct Remove Drying Recipe

Remove a Drying Recipe form Tinkers Construct from your game.

## Template
```json
    [
      {
        "command": "tic remove drying",
        "item": ["<modid>:<itemname>",0]
      }  
    ]
```

## Description

* command - (required) this specifies the command "tic remove drying" 
* item - (required) the item to no longer dry into.

## Example

Disable the salmon jerky recipe

```json
[
  "Disable salmon jerky",
  {
    "command": "tic remove drying",
    "item": [
      "tconstruct:edible",
      21
    ]
  }
]
```
