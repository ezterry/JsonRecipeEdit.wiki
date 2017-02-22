# Batch Update

This command is intended to do bach item/block updates currently it supports:
* stack size - change many item stack sizes
* tool damage - change the damage of many items

## Template
```json
    [
      {
        "command": "batch update",
        "type": "<action to run>",
        "to": 100,
        "from": -1
      }
    ]
```

## Description

* command - (required) this specifies the command "batch update" 
* type - (required) the action to run in batch, currently "stack size", or "tool damage"
* to - (required) the value to set the field to (ie stack size, or the tool durability)
* from - (optional) default (-1), if -1 make anything >= the "to" value equal "to", otherwise convert items with the "from" value to the "to" value 

## Examples

Change max stack size to 32, also make projectiles (eggs, snowballs, ect) only stack to 8

```json
[
  {
    "command": "batch update",
    "type": "stack size",
    "to": 32
  },
  {
    "command": "batch update",
    "type": "stack size",
    "to": 8,
    "from": 16
  }
]
```

Set wooden tools durability to 10:

```json
[
  {
    "command": "batch update",
    "type": "tool damage",
    "from": 59,
    "to": 10
  }
]
```