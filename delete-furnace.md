# Delete Furnace

Remove a recipe from the furnace

## Template
```json
    [
      {
        "command": "delete furnace",
        "item": ["<modid>:<itemname>",0]
      }  
    ]
```

## Description

* command - (required) this specifies the command "delete furnace" 
* item - (required) this is a list of 1 to 3 elements [item (required),meta (default=0),nbt (default "", and ignored for this command)]

## Example

Prevent using the furnace for making charcoal

```json
[
  {
    "command": "delete furnace",
    "item": [
      "minecraft:coal",
      1
    ]
  }
]
```