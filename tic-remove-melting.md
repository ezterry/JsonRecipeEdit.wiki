# Tinkers Construct Remove Melting Recipe

Prevent an item from melting into the smeltery

## Template
```json
    [
      {
        "command": "tic remove melting",
        "fluid": ["<fluid name>",1000]
      }  
    ]
```

## Description

* command - (required) this specifies the command "tic remove melting" 
* fluid - (required) find and remove all melting items that return the specified amount of this fluid.  (both fluid name and quantity in mb is required for this command)

## Example

Remove iron ingots from smelting (also re-melting any tool part that uses 1 ingot worth of metal)

```json
[
  "remove iron ingot melting",
  {
    "command": "tic remove melting",
    "fluid": [
      "iron",
      144
    ]
  }
]
```
