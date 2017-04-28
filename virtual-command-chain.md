# Virtual Command Chains

Virtual command chains let you chain commands together in the jsonScript to be run in the background while the world is running.

This allows many features of "Game mode 4" modules, that are automatically running in the new world without actually placing command blocks in world. (in addition on servers enable-command-block is not required)

## Template

```json
  {
    "command": "virtual command chain",
    "trigger": "<trigger>",
    "dim": "*",
    "filter": "",
    "log": false,
    "name": "CommandChain",
    "chain": [
      "<commands>"
    ]
  },

```
## Description

* command - (required) this specifies the command "virtual command chain"
* trigger - (required) the trigger we run on, options are:
 * "Always" - every tick (unless filtered)
 * "PlayerJoin" - when a player joins the world/server
 * "ServerStart" - when the server/world starts
 * "OnSet: <tag>" - when a tag is set with the '/jsonRecipeEdit set <tag>' command (not called if already set)
 * "OnClear: <tag>" - when a tag is cleared with the '/jsonRecipeEdit clear <tag>' (not called if already cleared)
 * "Run: <name>" - when requested to run directly with the '/jsonRecipeEdit run <name>' command, calling this just calls all chains with this trigger 
Note: multiple chains may use the same trigger
* dim: (optional) run only in the dimension number provided (use "*" to run in all dimensions) the number may be provided either as a string or number (default: "*")
* filter: (optional) only run the chain if the filter is active (always run if empty: "") (default: "")
 * "@<ticks>" run at <ticks> number of ticks into the day, example ("@6000" will run at noon)
 * "%<ticks>" run ever <ticks> ticks (example "%20" will run once a second
 * "=<tag>" run if the <tag> is set
 * "!<tag>" run if the <tag> is cleared
 * "?<odds>" based on a random number there is a 1 in odds chance this will run, otherwise it will not
* log: (optional) log command output if true, otherwise stay silent (default: false)  
* name: (optional) name of the chain, useful for debugging, and shown if you use /say default CommandChain
* chain: (required) a list of minecraft commands to be run in order, if one fails, the chain will return not continue on.

## Examples

[Starting Inventory](https://gist.github.com/ezterry/26fb07d361435fa76d75177fe9e43e66) - use this template to give your players items on their first login

## New mod provided commands

the "/jsonRecipeEdit" provides various helper commands to extend the chain functionality.  (in most cases chains and command blocks will call this but it can be also used for admin based shortcuts)

* /jsonRecipeEdit set <tagname>: if not already set, set the tag <tagname> and call chains "OnSet: <tagname>"
* /jsonRecipeEdit clear <tagname>:  if already set, clear the tag <tagname> and call chains "OnClear: <tagname>"
* /jsonRecipeEdit test <tagname>: get the current state of a tag (succeed if set, fail otherwise)
* /jsonRecipeEdit list: give a list of all the currently set tags (anything not listed is not set)
* /jsonRecipeEdit run <chainname>: call chains "Run: <chainname>"
* /jsonRecipeEdit runone <chainone> <chaintwo> ...: when more than 1 chain is provided, pick one of <chainone>, <chaintwo>, ect and call that chain "Run: <chain?>" on it (same as the run command for the randomly chosen chain name, the reset will not be called)
* /jsonRecipeEdit runin <radius> <chainname>: call chains "Run: <chainname>" at the current location (if radius is 0) or a random location in the cube radius block in the +/- xyz around the current location. (this is unlike run/runone where the command is run at world spawn or 0/0 depending on the dimension).