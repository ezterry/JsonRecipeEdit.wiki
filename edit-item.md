# Edit Item

The edit item command lets you edit various parameters of a in game item
unlike most commands here, the optional values default to the leaving the state of the block as is, rather than
a specific value.

## Template
```json
    [
      {
        "command": "edit item",
        "itemname": "<modid:name>",
        "harvestlevel": ["tool",0],
        "unlocalizedname": "<mod>:name",
        "maxdamage": 101,
        "norepair": false,
        "maxstack": 64
      }
    ]
```

## Description

* command - (required) this specifies the command "edit block" 
* itemname - (required) the name of the item (ie: "minecraft:stone") note this works on all forms of the block so meta is not possible to pass in.
* harvestlevel - (optional) set the harvest level this item can mine when used as a tool in the list format: ``[ "tool" , level ]`` (tool is usually one of "pickaxe","shovel","axe", and level 0 to 3)
* unlocalizedname - (optional) this is the name that will be looked up in the resource translation file.. usually its best not to rename this, and just override the translation
* maxdamage - (optional) if provided set the max damage (durability) an item can have
* norepair - (optional) if set to true will mark the item as not being repairable (ie 2 don't craft to a repaired version)
* maxstack - (optional) set the max stack size (between 1 and 64) for this item.

remember only include parameters you intend to change as some combinations may impact the stability of the pack.