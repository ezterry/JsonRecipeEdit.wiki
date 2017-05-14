# Actually Additions Add Crusher Recipe

Add a recipe to the actually additions crusher

## Template
```json
    [
      {
        "command": "aa add crusher",
        "input": ["<modid>:<itemname>",0],
        "outputone": ["<modid>:<itemname>",0],
        "outputonecount": 1,
        "outputtwo": ["<modid>:<itemname>",0],
        "outputtwocount": 1,
        "chance": 5
      }  
    ]
```

## Description

* command - (required) this specifies the command "aa add crusher" 
* input - (required) the input item to be crushed
* outputone - (required) the primary output item to be returned
* outputonecount - (optional) the size of the stack to return (default 1)
* outputtwo - (optional) the secondary output (default empty stack)
* outputtwocount - (optional) the size of the stack to return when the secondary output is dropped.
* chance - (optional) if outputtwo is provided, the odds of the secondary will drop from 0 - never to 100 - always.  (default 5)

## Example

Crush mycelium into dirt and a 50% chance of a brown mushroom

```json
[
  {
    "command": "aa add crusher",
    "input": ["minecraft:mycelium"],
    "outputone": ["minecraft:dirt"],
    "outputtwo": ["minecraft:brown_mushroom"],
    "chance": 50
  }
]
```
