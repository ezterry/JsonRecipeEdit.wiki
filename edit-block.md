# Edit Block

The edit block command lets you edit various parameters of a single block
unlike most commands here, the optional values default to the leaving the state of the block as is, rather than
a specific value.

## Template
```json
    [
      {
        "command": "edit block",
        "block": "<mod:blockname>",
        "hardness": 1.0,
        "resistance": 0.5,
        "unbreakable": false,
        "harvestlevel": ["tool",0],
        "unlocalizedname": "<mod>:name",
        "lightlevel": 0.0,
        "lightopacity": 255,
        "slipperiness": 0.6
      }
    ]
```

## Description

* command - (required) this specifies the command "edit block" 
* block - (required) the name of the block (ie: "minecraft:stone") note this works on all forms of the block so meta is not possible to pass in.
* hardness - (optional) if provided set the hardness of the block (also updates resistance)
* resistance - (optional) if provided set the resistance, this is done after the hardness check, thus overrides it
* unbreakable - (optional) if true sets the block to be unbreakable with a tool (hardness = -1) otherwise do nothing, to make an unbreakable block breakable set its hardness instead.
* harvestlevel - (optional) set the harvest level of the block a list in the format ["tool",level] (tool is usually one of "pickaxe","shovel","axe", and level is a number for the level of tool required for drops 0 wood/gold, 1 stone, 2 iron, 3 diamond
* unlocalizedname - (optional) this is the name that will be looked up in the resource translation file.. usually its best not to rename this, and just override the translation
* lightlevel - (optional) set the blocks light emit level (1.0 = glowstone, 0.0 = standard block)
* lightopacity - (optional) light blocked by this block, 255 = solid, 0 = transparent to light (not visually)
* slipperiness - (optional) how slippery the block is.


remember only include parameters you intend to change since in some cases changing these values may reduce the stability of the pack.