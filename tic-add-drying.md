# Tinkers Construct Add Drying Recipe

Add a Drying Recipe to Tinkers Construct for your game.

## Template
```
    [
      {
        "command": "tic add drying",
        "input": "oreDict" or [<item>,meta],
        "output": [<item>,0[,nbt]],
        "time": 6000
      }  
    ]
```

## Description

* command - (required) this specifies the command "tic add drying" 
* input - (required) either a string (for an ore dictionary entry) or the item to transform to the output
* output - (required) the item to return to transform into
* time - (optional) the number of ticks for the item to dry (default = 6000 or 5mins)

## Example

"Dry" Diorite into stone

```json
[
  "add diorite -> stone 10min",
  {
    "command": "tic add drying",
    "input": [
      "minecraft:stone",
      3
    ],
    "output": [
      "minecraft:stone"
    ],
    "time": 12000
  }
]
```
