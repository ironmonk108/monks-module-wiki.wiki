[[https://github.com/ironmonk88/monks-module-wiki/blob/1ec449767b72d24a3e80a8c4a6e0e842543aaf5d/MATT/Actions/Teleport/Teleport_Example.gif]]

# Teleport

Teleports the selected tokens. If this targets a player owned token and the destination is on a different scene, it will include a [[Change Scene|MATT-Change Scene]] for that player.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to select the triggering token as the action's target

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to select all tokens within the triggering tile as the action's target.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to select all player tokens on the scene as the action's target.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to target the current tokens as the action's target.

## Select Coordinates

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

You can select a specific location on the game canvas, or select the following entity types on the canvas to use them as the location.

To select a spot on a different scene, just click `Select Coordinates` then swap to the destination scene.

* [[Tiles]] <sup>Tagger</sup>
* [[Tokens]] <sup>Tagger</sup>

#### Please Select Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/1ec449767b72d24a3e80a8c4a6e0e842543aaf5d/MATT/Location_Details/Select_Location.png]]

You can double-click this field to bring up the location details window. You can manually enter coordinates or entity IDs here.

[[https://github.com/ironmonk88/monks-module-wiki/blob/1ec449767b72d24a3e80a8c4a6e0e842543aaf5d/MATT/Location_Details/Location_Details_Teleport.png]]

##### X & Y

* Use ``+ 100`` etc to teleport the token relative to it's current position; [[Space is Important|MATT-Space is Important]].
  * Both fields need to filled out, even if its just ``+ 0``.
  * You can use dice notation to move a random amount.

### Current Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Using this action following a [[Roll Table|MATT-Roll Table]] action, if the table's result is text entries properly formatted to coordinates, the token will teleport to those coordinates. ``{"x": 100, "y": 100}`` will teleport the token to 100, 100 for example.

[[https://github.com/ironmonk88/monks-module-wiki/blob/9e68cd4620175c9965e536e954f902108c3ff94e/MATT/Actions/Pan_Canvas/Pan_Canvas_from_Roll_Table.png]]

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Teleports the target entity to another entity with the designated Tag. If there are multiple entities with identical Tags present, one is randomly selected. See Select Coordinates for valid entity types; attempting to use a type not listed there as the destination will result in failure and errors.

## Positioning

This field only appears if a tile is directly targeted or a Tag is being used. It allows you select where the token will be teleported to within the destination tile.

* Random Within
* Center
* Relative to Entry
  * If the token enters the teleporter tile in the upper left corner, it will teleport to the upper left corner of the destination tile.
  * This isn't perfect; depending on your tile size, grid size, and whether `Snap to Grid` is on, it may be off slightly.

## Snap to Grid

[[https://github.com/ironmonk88/monks-module-wiki/blob/13fcef3d1668c071adb7f7b638d4e260899d4aaf/MATT/Snap_to_Grid.png]]

## Animate Canvas Pan

If the destination is on the same scene, this will pan the canvas to the destination.

## Delete Source Token

Deletes the original token when changing scenes. If this option is not used, the original token will instead be marked hidden. Upon teleporting back to this scene, it will use the original token & reveal it.

Requires a GM logged in or the players having access to delete tokens.

## Preserve Settings if Token Already Exists

Attempts to merge conditions if the same token exists on the destination scene.

## Avoid Other Tokens at Destination

Prevents tokens from stacking atop each other. This can place tokens through walls if there is no other available space.

## Wash Color

Overrides the default teleport wash color for this tile. Leave it blank to use the default. Enter ``transparent`` to hide the wash entirely.

## Notes

* Cross-scene teleporting requires a Gamemaster level user to be logged in.
* Cross-scene teleporting with `Delete Source Token` is going to mess up your combat tracker initiatives if its used in-combat. Its just how Foundry works, initiative is tied to the original token, which was deleted. There is no way around it besides not deleting the token.
* If the destination cannot be found, the token will instead continue to the original location.

# Page Last Updated

MATT 10.16