# Delete Recipe

This command removes a crating recipe from the system, this is done by searching all the recipes matching the test item/meta combination provided.

## Template
```json
    [
      {
        "command": "delete recipe",
        "item": ["<modid>:<itemname>",0]
      }  
    ]
```

## Description

* command - (required) this specifies the command "delete recipe" 
* item - (required) this is a list of 1 to 3 elements [item (required),meta (default=0),nbt (default "", and ignored for this command)]

