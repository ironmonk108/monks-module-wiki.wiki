# Teleport

Teleports the selected tokens, and plays an animation if JB2A & Sequencer modules are installed and active.


## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly teleport an entity. 

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to teleport the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to teleport all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to teleport all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to teleport the `current token collection`.

## Select Coordinates

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

You can select a specific location on the game canvas, or select the following entity types on the canvas to use them as the location; attempting to use one not listed here as the destination will result in failure and errors.

To select a spot on a different scene, just click `Select Coordinates` then swap to the destination scene.

* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]

#### Please Select Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/1ec449767b72d24a3e80a8c4a6e0e842543aaf5d/MATT/Location_Details/Select_Location.png]]

You can double-click this field to bring up the location details window. You can manually enter coordinates or entity IDs here.

[[https://github.com/ironmonk88/monks-module-wiki/blob/1ec449767b72d24a3e80a8c4a6e0e842543aaf5d/MATT/Location_Details/Location_Details_Teleport.png]]

##### X & Y

* Use ``+ 100`` etc to teleport the token relative to it's current position; [[Space is Important|MATT-Space is Important]].
  * Both fields need to filled out, even if its just ``+ 0``.
  * You can use dice notation to move a random amount.
  * Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Teleports the target entity to this tile.

### Current Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Using this action following a [[Roll Table|MATT-Roll Table]] action, if the table's result is text entries properly formatted to coordinates, the token will teleport to those coordinates. ``{"x": 100, "y": 100}`` will teleport the token to 100, 100 for example.

[[https://github.com/ironmonk88/monks-module-wiki/blob/91e117c95648075f013fd21c6e132b9b0b400f1c/MATT/Actions/Teleport/Teleport_from_Roll_Table.png]]

## Snap to Grid

[[https://github.com/ironmonk88/monks-module-wiki/blob/13fcef3d1668c071adb7f7b638d4e260899d4aaf/MATT/Snap_to_Grid.png]]


## Notes

## Notes

* Requires [[Flash Token Bar 5E|https://foundryvtt.com/packages/flash-rolls-5e]] to be installed and active.
* Any issues with this action should be logged with [[Flash Token Bar 5E|https://foundryvtt.com/packages/flash-rolls-5e]].
* This does not have Tagger integration.
* Teleporting into a tile **does not** trigger `enter` triggers.
* Teleporting out of a tile **does not** trigger `exit` triggers.
* Unlike the default [[MATT Teleport|MATT-Teleport]], this action does not work cross-scenes.

# Page Last Updated
* Foundry 13.351
* MATT 13.05
* Flash Token Bar 5E 1.22.3