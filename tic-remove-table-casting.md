# Tinkers Construct Remove Table Casting Recipe

Remove a casting table recipe, note unlike most remove functions this requires the inputs to match rather than the output (this is due to a limitation in TiC's data structure for this recipe type)

## Template
```json
    [
      {
        "command": "tic remove table casting",
        "fluid": ["<fluid name>",1000],
        "cast": null or ["<item>",0,"<nbt>"]
      }  
    ]
```

## Description

* command - (required) this specifies the command "tic remove table casting" 
* fluid - (required) the fluid of the recipe that is to be removed (the amount is ignored)
* cast - null (if no cast is used for the recipe) or the item of the cast that you wish no longer to accept the given fluid.

## Example

Prevent the creation of coagulated blood

```json
[
  "disable coagulated blood",
  {
    "command": "tic remove table casting",
    "fluid": [
      "blood"
    ],
    "cast": null
  }
]
```
