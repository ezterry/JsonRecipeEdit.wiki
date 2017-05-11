# Tinkers Construct Remove Melting Recipe

Prevent an item from melting into the smeltery

## Template
```
    [
      {
        "command": "tic add melting",
        "input": "ordict", or ["item",meta,nbt],
        "output": ["fluid",1000]
      }  
    ]
```

## Description

* command - (required) this specifies the command "tic add melting" 
* input - (required) the ore dict (input: "ironOre") or item (input: [minecraft:iron_ore])
* output - the fluid stack (including amount) to return example: ["iron",144] (note 144mb = 1 ingot)

## Example

Make a Ore dictionary for slimy leaves and let them melt into (18mb) of blue liquid slime

```json
[
  "let slime leaves melt",
  {
    "command": "register ore",
    "name": "slimeLeaves",
    "items": [
      [
        "tconstruct:slime_leaves",
        0
      ],
      [
        "tconstruct:slime_leaves",
        1
      ],
      [
        "tconstruct:slime_leaves",
        2
      ]
    ]
  },
  {
    "command": "tic add melting",
    "input": "slimeLeaves",
    "output": [
      "blueslime",
      18
    ]
  }
]
```
