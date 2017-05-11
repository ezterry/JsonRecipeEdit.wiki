# Tinkers Construct Remove Basin Casting Recipe

Remove a casting basin recipe, note unlike most remove functions this requires the inputs to match rather than the output (this is due to a limitation in TiC's data structure for this recipe type)

## Template
```
    [
      {
        "command": "tic remove basin casting",
        "fluid": ["<fluid name>",1000],
        "cast": null or ["<item>",0,"<nbt>"]
      }  
    ]
```

## Description

* command - (required) this specifies the command "tic remove basin casting" 
* fluid - (required) the fluid of the recipe that is to be removed (the amount is ignored)
* cast - null (if no cast is used for the recipe) or the item of the cast that you wish no longer to accept the given fluid.

## Example

Remove the sand+blood = redsand recipe

```json
[
  "remove red sand",
  {
    "command": "tic remove basin casting",
    "fluid": [
      "blood"
    ],
    "cast": [
      "minecraft:sand"
    ]
  }
]
```
