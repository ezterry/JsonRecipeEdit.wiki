Here is a small demo JSON to make the following tweaks

* Replace the plan recipe for the 6 types of wood from 4 planks to 3
* Make/add to the "undeadDrops" ore dictionary both bones and rotten flesh
* make a mycelium recipe of 3 undeadDrops on top of 6 dirt (returns 6 mycelium)
* remove the charcoal furnace recipe
* remove charcoal from the ingredient list of JEI (if installed)
* add a furnace recipe to convert rotten flesh to leather
* add a special pumpkin recipe (shapeless) 1 pumpkin + 2 undeadDrops = a curse of binding pumpkin named "Bumpkin"

To test put the following in "config/jsonrecipeedit.json" and load with the Json Recipe Edit mod installed.

```
[
  "** Wood now makes 3 not 4 planks **",
  {
    "command": "delete recipe",
    "item": [
      "minecraft:planks",
      "*"
    ]
  },
  {
    "command": "shapeless recipe",
    "ingredients": {
      "a": [
        "minecraft:log",
        0
      ]
    },
    "count": 3,
    "result": [
      "minecraft:planks",
      0
    ]
  },
  {
    "command": "shapeless recipe",
    "ingredients": {
      "a": [
        "minecraft:log",
        1
      ]
    },
    "count": 3,
    "result": [
      "minecraft:planks",
      1
    ]
  },
  {
    "command": "shapeless recipe",
    "ingredients": {
      "a": [
        "minecraft:log",
        2
      ]
    },
    "count": 3,
    "result": [
      "minecraft:planks",
      2
    ]
  },
  {
    "command": "shapeless recipe",
    "ingredients": {
      "a": [
        "minecraft:log",
        3
      ]
    },
    "count": 3,
    "result": [
      "minecraft:planks",
      3
    ]
  },
  {
    "command": "shapeless recipe",
    "ingredients": {
      "a": [
        "minecraft:log2",
        0
      ]
    },
    "count": 3,
    "result": [
      "minecraft:planks",
      4
    ]
  },
  {
    "command": "shapeless recipe",
    "ingredients": {
      "a": [
        "minecraft:log2",
        1
      ]
    },
    "count": 3,
    "result": [
      "minecraft:planks",
      5
    ]
  },
  "** Make an undeadDrops ore dict of bones and rotten flesh **",
  {
    "command": "register ore",
    "name": "undeadDrops",
    "items": [
      [
        "minecraft:rotten_flesh"
      ],
      [
        "minecraft:bone"
      ]
    ]
  },
  "** A take on mycelium using the undeadDrops above**",
  {
    "command": "shaped recipe",
    "ingredients": {
      "d": [
        "minecraft:dirt",
        0
      ],
      "u": "undeadDrops"
    },
    "template": [
      "uuu",
      "ddd",
      "ddd"
    ],
    "count": 6,
    "mirrored": false,
    "result": [
      "minecraft:mycelium"
    ]
  },
  "** Disable charcoal (from furnace) **",
  {
    "command": "delete furnace",
    "item": [
      "minecraft:coal",
      1
    ]
  },
  "** Now that we can't make charcoal, remove it from JEI **",
  {
    "command": "hide in jei",
    "item": [
      "minecraft:coal",
      1
    ]
  },
  "** Rotten flesh to leather **",
  {
    "command": "add furnace",
    "input": [
      "minecraft:rotten_flesh",
      "*"
    ],
    "output": [
      "minecraft:leather"
    ]
  },
  "** Troll Pumpkin (unbinding + craftable) **",
  {
    "command": "shapeless recipe",
    "ingredients": {
      "a": [
        "minecraft:pumpkin",
        0
      ],
      "b": "undeadDrops",
      "c": "undeadDrops"
    },
    "count": 1,
    "result": [
      "minecraft:pumpkin",
      0,
      "{display:{Name:\"Bumpkin\"},ench:[{id:10,lvl:1}]}"
    ]
  }
]
```