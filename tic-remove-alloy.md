# Tinkers Construct Remove Alloy

This command removes all TiC alloy recipes where the output fluid matches the configured ones.

## Template
```json
    [
      {
        "command": "tic remove alloy",
        "fluid": ["fluid",1000]
      }  
    ]
```

## Description

* command - (required) this specifies the command "tic remove alloy" 
* fluid - (required) the fluid to no longer be a alloy(note amount is ignored)
## Example

Disable the salmon jerky recipe

```json
[
  "remove manyullyn",
  {
    "command": "tic remove alloy",
    "fluid": [
      "manyullyn"
    ]
  }
]
```
