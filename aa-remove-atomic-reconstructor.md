# Actually Additions Remove from the Atomic Reconstructor

This removes a recipe from the atomic reconstructor

## Template
```json
    [
      {
        "command": "aa remove atomic reconstructor",
        "item": ["<modid>:<itemname>",0]
      }  
    ]
```

## Description

* command - (required) this specifies the command "aa remove atomic reconstructor" 
* item - (required) the (result) item of the recipe(s) to remove

## Example

Remove the rotten flesh to leather recipe

```json
[
  {
    "command": "aa remove atomic reconstructor",
    "item": ["minecraft:leather"]
  }
]
```
