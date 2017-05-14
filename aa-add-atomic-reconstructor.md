# Actually Additions Add new Atomic Reconstructor Recipe

Creates a new Atomic Reconstructor recipe.

## Template
```json
    [
      {
        "command": "aa add atomic reconstructor",
        "input": ["<modid>:<itemname>",0],
        "output": ["<modid>:<itemname>",0],
        "energy": 50
      }  
    ]
```

## Description

* command - (required) this specifies the command "aa add atomic reconstructor" 
* input - (required) the item to be reconstructed
* output - (required) the resulting item left for the user
* energy - (required) the amount of energy that will be used by the conversion.

## Example

Allow the Atomic Reconstructor to convery TiC monster jerky to leather

```json
[
  {
    "command": "aa add atomic reconstructor",
    "input": ["tconstruct:edible",10],
    "output": ["minecraft:leather"],
    "energy": 9500
  }
]
```
