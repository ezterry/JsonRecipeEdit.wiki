# Actually Additions Add Empowerer Recipe

Add a new recipe to the empowerer.

## Template
```json
    [
      {
        "command": "aa add empowerer",
        "input": ["<modid>:<itemname>",0],
        "output": ["<modid>:<itemname>",0],
        "modifiers":[
          ["<modid>:<modifier1>",0],
          ["<modid>:<modifier2>",0],
          ["<modid>:<modifier3>",0],
          ["<modid>:<modifier4>",0]
        ],
        "color": [255,105,180],
        "time": 50,
        "energy": 5000
      }  
    ]
```

## Description

* command - (required) this specifies the command "aa add empowerer" 
* input - (required) the item to be reconstructed
* output - (required) the resulting item
* modifiers - (required) a list of the 4 modifies to be put on the north, south, east, and west display stands.
* color - (optional) the color of the crafting beams this is a list of 3 integers for R,G, and B each range from 0 to 255.  (default [255,105,180])
* time - (required) the amount of time the craft takes
* energy - (required) the amount of energy that will be used per item display stand. (thus 1/4 the total)

## Example

Re-add the "dimond" crystal recipes (removed in aa remove empowerer examples) and add in replacement recipes using tinkers construct grout instead of clay.

```json
[
  {
    "command": "aa add empowerer",
    "input": ["actuallyadditions:item_crystal",2],
    "output": ["actuallyadditions:item_crystal_empowered",2],
    "modifiers": [
      ["minecraft:clay_ball"],
      ["minecraft:clay_ball"],
      ["tconstruct:soil",0],
      ["minecraft:dye",12]
    ],
    "energy": 5000,
    "time": 50
  },
  {
    "command": "aa add empowerer",
    "input": ["actuallyadditions:block_crystal",2],
    "output": ["actuallyadditions:block_crystal_empowered",2],
    "modifiers": [
      ["minecraft:clay_ball"],
      ["minecraft:clay_ball"],
      ["tconstruct:soil",0],
      ["minecraft:dye",12]
    ],
    "color": [255,90,90],
    "energy": 50000,
    "time": 500
  }
]
```
