# Tinkers Construct Add Casting (table) Recipe

Recipes from pouring fluids into a casting table (optionally with an item or cast in it)

## Template
```
    [
      {
        "command": "tic add table casting",
        "fluid": ["fluid",1000],
        "cast": null, "ordict", or ["item",meta,nbt],
        "output": ["item",0,"nbt"],
        "consumecast": true,
        "switchoutput": false
      }  
    ]
```

## Description

* command - (required) this specifies the command "tic add table casting" 
* cast - (required) can either be null (no cast), a string for an oreDict entry, or an item array [item,meta,nbt]
* output - (required) the item [item, meta, nbt' returned when a craft is complete
* consumecast - (optional) if the cast/item is burned at the end of the craft (default true) (this is ignored if cast=null)
* sqitchoutput - (optional) result is put into the table as the current cast. (default false)(this is ignored if cast=null)

## Example

```json
  "slime sapling",
  [
  "slime sapling",
  {
    "command": "tic add basin casting",
    "output": [
      "minecraft:beef",
      0
    ],
    "cast": [
      "minecraft:porkchop"
    ],
    "consumecast": true,
    "switchoutput": true,
    "fluid": [
      "blood",
      72
    ]
  }
]
```