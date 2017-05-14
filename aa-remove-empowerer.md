# Actually Additions Remove Recipe from the Empowerer

This removes a recipe from the Empowerer

## Template
```json
    [
      {
        "command": "aa remove empowerer",
        "item": ["<modid>:<itemname>",0]
      }  
    ]
```

## Description

* command - (required) this specifies the command "aa remove empowerer" 
* item - (required) the (result) item of the recipe(s) to remove

## Example

Remove the "diamond" crystal recipes

```json
[
  {
    "command": "aa remove empowerer",
    "item": ["actuallyadditions:item_crystal_empowered",2]
  },
  {
    "command": "aa remove empowerer",
    "item": ["actuallyadditions:block_crystal_empowered",2]
  }
]
```
