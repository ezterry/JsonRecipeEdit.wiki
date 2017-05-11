Skip to content
This repository
Search
Pull requests
Issues
Gist
 @ezterry
 Sign out
 Unwatch 1
  Star 1
 Fork 0 ezterry/JsonRecipeEdit
 Code  Issues 0  Pull requests 0  Projects 0  Wiki  Pulse  Graphs  Settings
 Delete Page Page History New Page
Editing tic add melting
 
tic add melting
Write  Preview
h1 h2 h3      B i        Edit mode:  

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

Edit Message

Write a small message here explaining this change. (Optional)
Save Page
Contact GitHub API Training Shop Blog About
© 2017 GitHub, Inc. Terms Privacy Security Status Help