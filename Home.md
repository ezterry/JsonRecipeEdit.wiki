<img style="width:128px;height:128px;" width="128" height="128" src="https://github.com/ezterry/JsonRecipeEdit/blob/master/src/main/resources/jsonrecipeedit.png" alt="JSON Recipe Edit Logo" align="right">
# Json Recipe Edit

JSON Recipe Edit is a Minecraft intended to provide a way for modpack creators to customize many elements of their pack.

It works by having a single json file the pack creator makes, this file is called the json script and is evaluated after all mods are initialized.

Here many types of tweaks are possible such as updating recipes and other parameters. In many ways this makes JSON Recipe Editor a mod related to minetweaker / crafttweaker, however with a different runtime, and no way to reload once the world is loaded, means some things possible in this mod can't be done in minetweaker, and some things in minetweaker can't be done in this mod.

In addition of the reasons for this mod is to have a simple way of updating recipes without waiting for minetweaker and/or clones to update the the newest versions of Minecraft.

## How to use

The mod is placed into the mods directory, in addition the mod pack creator must put a jsonrecipeedit.json into the config directory.  This json contains the "commands" to run during Minecraft startup to change recipes and other pack features.

## Json Scripts

The json script has a root node of an array "[]", in this array can either be strings (that are ignored as comments) or objects that must be one of the Json Recipe Edit commands.

Thus at a high level the json script in config/jsonrecipeedit.json has the following structure
```
   [
     "** I am a comment **",
     {
        command:"<command name here>",
        <other command parameters>
     }
   ]
```
note: comments are completely optional but will help you organize the script

The command name determines what command you intend to have executed. Each command has its own set of required and
optional fields as described in the command documentation, and shown in the sample scripts.

### Examples

Here are some example scripts (config/jsonrecipeedit.json) to help you get started

* [Sample1](Sample1) - a simple vanilla only scripts to test the v0.1 launch

## Commands


The current commands built into JsonRecipeEdit

* [add fuel item](add-fuel-item) - make an item a furnace fuel
* [add furnace](add-furnace) - add a furnace smelting recipe
* [anvil craft recipe](anvil-craft-recipe) - add a crafting recipe to the anvil
* [batch update](batch-update) - update specific items settings in bulk
* [block drops](block-drops) - Configure what blocks drop when a player breaks a block
* [delete furnace](delete-furnace) - delete a furnace smelting recipe
* [delete recipe](delete-recipe) - remove a crafting recipe
* [edit block](edit-block) - Edit the properties of an in game block
* [edit item](edit-item) - Edit the properties of an in game item
* [hide in jei](hide-in-jei) - hide an item form the JEI ingredient listing
* [include](include) - Include, and evaluate, an additional Json Script
* [register ore](register-ore) - register (add) item(s) to a OreDictionary entry
* [shaped recipe](shaped-recipe) - add a new shaped crafting recipe
* [shapeless recipe](shapeless-recipe) - add a new shapeless crafting recipe
* [tool crafting](tool-crafting) - Shapeless tool crafting (uses the tool durability)
* [virtual command chain](virtual-command-chain) - run virtual command block chains

### Tinkers Construct Integration

If tinkers construct is installed these additional commands are available

* [tic remove drying](tic-remove-drying) - Remove a drying rack recipe
* [tic add drying](tic-add-drying) - Add a drying rack recipe
* [tic remove melting](tic-remove-melting) - remove a smeltery melting recipe
* [tic add melting](tic-add-melting) - add a smeltery melting recipe
* [tic remove table casting](tic-remove-table-casting) - remove casting table recipe
* [tic add table casting](tic-add-table-casting) - add a casting table recipe
* [tic remove basin casting](tic-remove-basin-casting) - remove casting table recipe
* [tic add basin casting](tic-add-basin-casting) - add a casting table recipe
* [tic remove alloy](tic-remove-alloy) - remove a smeltery alloy recipe
* [tic add alloy](tic-add-alloy) - add a smeltery alloy recipe

### Actually Additions Integration

If actually additions is installed these additional commands are available

* [aa remove crusher](aa-remove-crusher) - Remove a recipe from the crusher
* [aa add crusher](aa-add-crusher) - Add a recipe to the crusher
* [aa remove ball of fur](aa-remove-ball-of-fur) - remove a item from the possible ball of fur list
* [aa add ball of fur](aa-add-ball-of-fur) - add an item to get when a ball of fur is opened
* [aa remove treasure loot](aa-remove-treasure-loot) - remove an items from the undersea loot
* [aa add treasure loot](aa-add-treasure-loot) - add an item to the under sea loot
* [aa remove atomic reconstructor](aa-remove-atomic-reconstructor) - remove a reconstructor recipe
* [aa add atomic reconstructor](aa-add-atomic-reconstructor) - add a reconstructor recipe
* [aa remove empowerer](aa-remove-empowerer) - remove an empowerer recipe
* [aa add empowerer](aa-add-empowerer) - add an empowerer recipe

## Data Dumps

As a debug tool you (someone with op/command permission) can run a data dump on some of the internal Minecraft structures.  Simply run the command  '/jsonRecipeEdit datadump <dataname>'

Where dataname can be:
* items - give information about the items currently in the game in datadump/items.csv
* blocks - gives information about the blocks and blockstates in the game in datadumps/blocks.csv
* fluids - gives information about all the forge registered fluids into datadump/fluids.csv
* alloy (requires TiC to be installed) - give information about the Tinkers Construct alloy recipes.
* balloffur (requires actually additions) - give the possible ball of fur drops + chances
* aatreasure (requires actually additions) - give the possible actually additions treasure drops + chances

## Where to Download

Json Recipe Edit is on curseforge
https://minecraft.curseforge.com/projects/json-recipe-edit

## JSON Schema

To help Json Script creators ensure their JSON is valid a json schema has been provided including all the built in commands, and parameters.

The current version can be found at:
https://raw.githubusercontent.com/ezterry/JsonRecipeEdit/master/util/jsonrecipeedit.schema.json

You can use this to validate your schema using various programs (including intellij)

Some online resources include:

***http://json-schema.org/*** - This is the main web site of the json schema specification

***https://jsonschemalint.com/#/version/draft-04/markup/json*** - Paste the schema in the box on the left, and your json in the box on the right and it will turn red if there are any errors

***http://jsoneditoronline.org/#/*** - Here you can either import and save the schema, or add the link to the schema, then using the cloud based editor it will warn you of errors real time while editing with the json Recipe edit schema selected (note this site is not protected by https and I recommend keeping local backups)
