<img style="width:128px;height:128px;" width="128" height="128" src="https://github.com/ezterry/JsonRecipeEdit/blob/master/src/main/resources/jsonrecipeedit.png" alt="JSON Recipe Edit Logo" align="right">
# Json Recipe Edit

JSON Recipe Edit is a Minecraft intended to provide a way for modpack creators to customize many elements of their pack.

It works by having a single json file the pack creator makes, this file is called the json script and is evaluated after all mods are initialized.

Here many types of tweaks are possible such as updating recipes and other parameters. In many ways this makes JSON Recipe Editor a mod related to minetweaker / crafttweaker, however with a different runtime, and no way to reload once the world is loaded, means some things possible in this mod can't be done in minetweaker, and some things in minetweaker can't be done in this mod.

In addition of the reasons for this mod is to have a simple way of updating recipes without waiting for minetweaker and/or clones to update the the newest versions of Minecraft.

## How to use

The mod is placed into the mods directory, in addition the mod pack creator must put a jsonrecipeedit.json into the config directory.  This json contains the "commands" to run during Minecraft startup to change recipes and other pack features.

## Example scripts

Here are some example scripts

[Sample1](Sample1) - a simple vanilla only scripts to test the v0.1 launch

## Commands

The current commands built into JsonRecipeEdit

## JSON Schema

To help pack creators to validate the (possibly long) JSON without loading an entire pack:
