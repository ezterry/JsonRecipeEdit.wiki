# Hide in JEI

Hide an ingredient from JEI's listing on the right. The ingredient will still be shown if its part of a crafting recipe but you will not be able to search for it directly.  This is useful if you removed all ways of obtaining an item and don't wish to confuse your users by having it in the JEI list.

## Template
```json
    [
      {
        "command": "hide in jei",
        "item": ["<modid>:<itemname>",0]
      }  
    ]
```

## Description

* command - (required) this specifies the command "hide in jei" 
* item - (required) this is a list of 1 to 3 elements [item (required),meta (default=0),nbt (default "", and ignored for this command)]

## Example

This examples hides charcoal (coal:1) from the JEI ingredient listing.

```json
[
  {
    "command": "hide in jei",
    "item": [
      "minecraft:coal",
      1
    ]
  }
]
```
