# Triggering a Tile Via Door

By going to the `Triggers` section of a door's configuration window, you can set up that door to trigger tiles when its interacted with.

$\color{yellow}{\textsf{Important}}$: This requires the module setting `Door Triggers` to be enabled.

[[https://github.com/ironmonk108/monks-module-wiki/blob/9df59cc7b3bb8e20bbf73b3ff283424966a133c8/MATT/Triggering_Tile_via_Door/Door_Config_Trigger_Section.png]]

You can set up [[auto-landings|MATT-Landing#door-trigger-landings]] to have different sets of actions for each different door trigger.

[[https://github.com/ironmonk88/monks-module-wiki/blob/a0420e65f45d6938235ae48542f9b5499dd7b4a6/MATT/Logic/Landing/Automatic_Landings_Example_Door_Triggers.png]]

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Clicking this button will swap you to the tile layer; from here, click the tile you wish to have triggered on the selected door changes.

> Don't use this. Use Tagger or Tiles Under Door. -Crow

## [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Enter the name of a [[Tag|MATT-Use Tagger]] as the target; it works with Tagger's Wildcard system for prefabs.

## Use Tiles Under Door

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Any tiles touching the door with the [[Door Trigger|https://github.com/ironmonk88/monks-module-wiki/wiki/MATT-Trigger-Methods#door-trigger]] trigger method will be triggered. This will include a tile next to it when using things exactly on the grid, so adjust accordingly.

[[https://github.com/ironmonk88/monks-module-wiki/blob/b7613f9fca1e74d3eaedfcb15484a05ffe4836e4/MATT/Triggering_Tile_via_Door/Tiles_Under_Door.gif]]

## Door Changes

Check the various boxes to control when the door triggers the tile.

### On Open Door

The tile will trigger whenever the door is opened.

### On Close Door

The tile will trigger whenever the door is closed.

### On Lock Door

The tile will trigger whenever the door is locked.

### On Unlock Door

The tile will trigger whenever the door is unlocked.

### On Check Lock

The tile will trigger whenever an attempt is made to open the door while locked.

### On Secret Door

Whenever the door is changed to or from the "Secret" state, the tile will trigger.

If you have [[Monk's Wall Enhancement]] installed, you can use `Ctrl + right-click` on a closed door to toggle a door between secret and not secret if you have that option enabled.

## $\color{red}{\textsf{Known Issues}}$

* Secret doors currently do not trigger when the door is closed, *unless* you have a `_doorsecret` auto-landing, which is intended to run when the door becomes secret/becomes public, not when the door is closed. See [[https://github.com/ironmonk108/monks-active-tiles/issues/828]].

## Notes

* The core setting `Left-Click to Release Objects` may interfere with these triggers.
* The MATT setting `Allow Door Click-Through` may interfere with these triggers. As this setting was originally added as a placeholder until proper door triggers could be added, this setting can usually be left disabled.
* `Lock` & `Secret` will be triggered simultaneously if both are enabled on the door.

## Page Last Updated
* Foundry 14.364
* MATT 14.01