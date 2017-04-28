# Block Drops

This command lets you edit the drops (items) that appear when you break a block in world

## Template
```json
    [
      {
        "command": "block drops",
        "droporiginal":true,
        "dropone":false,
        "fortunemultiplier":1.10,
        "dropchance":-1.0,
        "exp": -1,
        "drops":[
          {
            "count":1,
            "item":["<MODID>:<name>",0,"<nbt>"],
            "weight":1.0
          }
        ],
        "silkdropone": true,
        "silktouch": [
          {
            "item": ["minecraft:iron_ore"],
            "count": 1,
            "weight": 1
          }
        ],
        "block":"<MODID>:<name>",
        "meta":""
      }  
    ]
```

## Description
* command - (required) this specifies the command "block drops" 
* droporiginal - (optional) keep the items the block has already dropped (default true) if you want to block built in drops set this to false
* dropone - (optional) If true we will run in "Drop One" mode vs the "default" mode  (default false)
* fortunemultiplier - (optional) in default mode, all item weights will be multiplied by this figure for each level of fortune the player's tool has, set to "1.0" to make fortune not apply. (default 1.1)
* dropchance - (optional) This is the MC built in drop chance if set <0 we use the default chance for the block, otherwise we use the provided value: In most cases you can either leave this the default (-1) or set it to 1.0, return all blocks.
* exp - (optional) the experience to drop if broken without silk touch, this will overwrite the original, so setting quartz_ore to 0 makes it drop no exp (default -1: ie drop the block's original experience)
* drops - (required)Each element is an object of three items (this list can be empty [] but must be included)
 * count - (optional) number of items in this child stack
 * item - (required) this is the item to return count of, and is defined in an array of 1 - 3 items:
    * (required) item in <mod:item> format ie "minecraft:stone"
    * (optional) the meta value of the returned item (default: 0)
    * (optional) a string of the nbt value of the item, remember to escape any quotes. (default: "")
* silkdropone - (optional) when silk touched do we run in drop one mode (see "dropone" above) default: same as dropone
* silktouch - (optional) if included use these drop odds/items rather than the "drops" list, can be an empty list [] to indicate no drops. (if not included at all "drops" will be used for silk touch)
* block - (required) This is the block being broken
* meta - (optional) the meta data of the block being broken

## Modes

Drop One:

Here we add one block to be dropped at random from the drops list based on the weights, so if you have Cobblestone with a weight of 4.0, and gravel with 1.0, 4 out of 5 times you will get cobble, but the rest gravel.

Default:

The default mode will add blocks based on the weights given directly.  If cobble is set to 0.8 and gravel is set to 0.2, 80% of the time it will drip cobble, and 20% of the time it will drop gravel, but these can overlap meaning sometimes it will drop both, and other neither. (if use use a number > 1.0 say 2.3, 30% of the time it will return 3 stacks, and 70% only 2)

## Example

When you break dirt drop sand 100% of the time, but only drop dirt 40% of the time.  Fortune will increase your odds, possibly giving you multiple sand on a drop

```json
[
  "**block drops**",
  {
    "command":"block drops",
    "droporiginal":true,
    "dropone":false,
    "fortunemultiplier":1.10,
    "dropchance":-1.0,
    "drops":[
      {
        "count":1,
        "item":["minecraft:dirt"],
        "weight":0.4
      },
      {
        "count":1,
        "item":["minecraft:sand"],
        "weight":1.0
      }
    ],
    "block":"minecraft:dirt",
    "meta":""
  }
]
```

Make iron drop like a gen (nuggets+exp when broken without silk touch, ore with):
```json
[
  {
    "command": "block drops",
    "block": "minecraft:iron_ore",
    "droporiginal": false,
    "exp": 10,
    "dropone": false,
    "fortunemultiplier": 1.4,
    "drops": [
      {
        "item": ["minecraft:iron_nugget"],
        "count": 1,
        "weight": 3.81
      }
    ],
    "silkdropone": true,
    "silktouch": [
      {
        "item": ["minecraft:iron_ore"],
        "count": 1,
        "weight": 1
      }
    ]
  }
]
```