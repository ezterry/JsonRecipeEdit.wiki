# Anvil Craft Recipe

Adds a crafting recipe to the anvil.  (This is more of a craft than a repair, but requiring experience)
If JEI is installed the recipe is also imported into jei

## Template
```json
    [
      {
        "command": "anvil craft recipe",
        "original": ["<modid:item>",0,""],
        "modifier": ["<modid:item>",0,""],
        "modifiercount": 1,
        "result": ["<modid:item>",0,""],
        "count": 1,
        "levels": 5
      }
    ]
```

## Description

* command - (required) this specifies the command "anvil craft recipe" 
* original - (required) left slot: the initial/original item to be crafted, any nbt component included must match identically to the user provided item
* modifier - (required) right slot: the repair/modify item in the craft, any nbt component included must match identically to the user provided item
* modifiercount - (optional) default 1: how many modifiers each craft costs
* result - (required) the resulting item from the craft
* count - (optional) default 1 - number of items given per craft
* levels - (required) cost in levels of the crafting operation.

## Example

make it required to use the anvil to craft iron, gold, and diamond picks

```json
[
  "remove crafting recipes for iron,gold, and diamond picks",
  {
    "command": "delete recipe",
    "item": [
      "iron_pickaxe",
      "*"
    ]
  },
  {
    "command": "delete recipe",
    "item": [
      "golden_pickaxe",
      "*"
    ]
  },
  {
    "command": "delete recipe",
    "item": [
      "diamond_pickaxe",
      "*"
    ]
  },
  "add anvil crafting for metal picks",
  {
    "command": "anvil craft recipe",
    "original": [
      "minecraft:stone_pickaxe"
    ],
    "modifier": [
      "minecraft:iron_ingot"
    ],
    "modifiercount": 3,
    "result": [
      "iron_pickaxe"
    ],
    "levels": 3,
    "count": 1
  },
  "add anvil crafting for metal picks",
  {
    "command": "anvil craft recipe",
    "original": [
      "minecraft:stone_pickaxe"
    ],
    "modifier": [
      "minecraft:gold_ingot"
    ],
    "modifiercount": 3,
    "result": [
      "golden_pickaxe"
    ],
    "levels": 3,
    "count": 1
  },
  "add anvil crafting for metal picks",
  {
    "command": "anvil craft recipe",
    "original": [
      "minecraft:iron_pickaxe"
    ],
    "modifier": [
      "minecraft:diamond"
    ],
    "modifiercount": 3,
    "result": [
      "diamond_pickaxe"
    ],
    "levels": 6,
    "count": 1
  },
  "add anvil crafting for metal picks",
  {
    "command": "anvil craft recipe",
    "original": [
      "minecraft:golden_pickaxe"
    ],
    "modifier": [
      "minecraft:diamond"
    ],
    "modifiercount": 3,
    "result": [
      "diamond_pickaxe"
    ],
    "levels": 12,
    "count": 1
  }
]
```