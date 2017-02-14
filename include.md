# Include

This command loads (imports) and evaluates a separate (child) json script.
This makes it easier to maintain large change sets by splitting it into multiple files.

## Template
```json
    [
      {
        "command": "include",
        "file": "path/to/file"
      }  
    ]
```

## Description

* command - (required) this specifies the command "include" 
* file - file (based on the game directory to load (ie the original is "config/jsonrecipeedit.json")

## Best Practices

The following guidelines are recommended:
* recursion (loading a file from its self or a child) is not allowed (game will crash)
* If using include it is recommended that you put all includes in "config/jsonrecipeedit.json" and point to files in "jsonScripts/*", while included files can include more files nesting is not recommended.

## Example

Here we conduct the multiple action process of disabling charcoal by including a child json script "jsonScripts/disableCharcoal.json"  For this the following two files must be in your pack:

``config/jsonrecipeedit.json:``
```json
[
  "disable charcoal",
  {
    "command": "include",
    "file": "jsonScripts/disableCharcoal.json"
  }
]
```

``jsonScripts/disableCharcoal.json:``
```json
[
  {
    "command": "delete furnace",
    "item": "minecraft:coal",
    "meta": 1
  },
  {
    "command": "hide in jei",
    "item": [
      "minecraft:coal",
      1
    ]
  }
]
```

