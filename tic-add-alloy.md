# Tinkers Construct Add Alloy

From the list of fluids, generate an alloy recipe.
Note this ought to be the smallest number to generate the correct ratio between all the fluids.

## Template
```json
    [
      {
        "command": "tic add alloy",
        "output": ,
        "components": [
          ["fluid",1000],
          ["fluid",1000],
          ...
        ]
      }  
    ]
```

## Description

* command - (required) this specifies the command "tic add alloy" 
* fluid - (required) the resulting alloy fluid (and number of mb per "craft")
* components - (required) a list of fluids (and amounts per "craft") of all the alloy components.

## Example

Change manyullyn recipe (2 parts cobalt and 2 parts ardite give 2 parts manyllyn) to require iron and gold as well, but not gives 2 ingots from the 4 provided)

```json
[
  "remove manyullyn",
  {
    "command": "tic remove alloy",
    "fluid": [
      "manyullyn"
    ]
  },
  {
    "command": "tic add alloy",
    "output": [
      "manyullyn",
      4
    ],
    "components": [
      [
        "cobalt",
        2
      ],
      [
        "ardite",
        2
      ],
      [
        "iron",
        2
      ],
      [
        "gold",
        2
      ]
    ]
  }
]
```
