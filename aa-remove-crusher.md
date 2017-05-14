# Actually Additions Remove Crusher Recipe

Remove a recipe from the actually additions crusher

## Template
```json
    [
      {
        "command": "aa remove crusher",
        "input": ["<modid>:<itemname>",0]
      }  
    ]
```

## Description

* command - (required) this specifies the command "aa remove crusher" 
* input - (required) the item to be crushed (note this is the input item not either output option)

## Example

Remove the crusher recipe converting sugar cane to sugar

```json
[
  "Remove crusher recipe for sugar cane",
  {
    "command": "aa remove crusher",
    "input": ["minecraft:reeds"]
  }
]
```
