# Move

Moves the selected entities.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly move an entity; the following entity types are able to be targeted.

* [[Drawings|Core-Drawings]]
* [[Lights|Core-Lights]]
* [[Sounds|Core-Sounds]]
* [[Templates|Core-Templates]]
* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to move the tile itself.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to move the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to move all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to move all player tokens on the scene.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to move the current action collection.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to move all entities that have a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Drawings|Core-Drawings]] <sup>Tagger</sup>
* [[Lights|Core-Lights]] <sup>Tagger</sup>
* [[Sounds|Core-Sounds]] <sup>Tagger</sup>
* [[Templates|Core-Templates]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Select Coordinates

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

You can select a specific location on the game canvas, or select the following entity types on the canvas to use them as the location.

* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]

#### Please Select Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/bdbea6d5d0329e8a7b00a322c1e0696ae2d83c92/MATT/Location_Details/Select_Location.png]]

You can double-click this field to bring up the location details window. You can manually enter coordinates or entity IDs here.

[[https://github.com/ironmonk88/monks-module-wiki/blob/bdbea6d5d0329e8a7b00a322c1e0696ae2d83c92/MATT/Location_Details/Location_Details_Move.png]]

##### X & Y

* Use ``+ 100`` etc to incrementally move the entity relative to it's current position; [[Space is Important|MATT-Space is Important]].
  * Both the `X` and `Y` fields need to filled out, even if its just ``+ 0``.
  * You can use dice notation to move a random amount.
  * Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].

### Current Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Using this action following a [[Roll Table|MATT-Roll Table]] action, if the table's result is text entries properly formatted to coordinates, the entity will move to those coordinates. ``{"x": 100, "y": 100}`` will move the entity to 100, 100 for example.

[[https://github.com/ironmonk88/monks-module-wiki/blob/2b172d48052e43b6a1516cc0f78e5d40991558a6/MATT/Actions/Move/Move_from_Roll_Table.png]]

### Original Destination

[[https://github.com/ironmonk88/monks-module-wiki/blob/8a4db4d356488f5f5413ff1a2fce78d36a72008b/MATT/MATT_Targeting/Original_Location.png]]

This location can be used in conjunction with [[Stop Token Movement|MATT-Stop Token Movement]] to have the triggering token continue to where they were moving prior to triggering the tile and having their movement stopped. This does have a slight delay that observant players may notice.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Moves the target entity to another entity with a tag matching your [[Use Tagger|MATT-Use Tagger]] settings. If there are multiple entities with identical Tags present, one is randomly selected as the destination. 
This option only works with ``Active Scene``; attempting to move to an off-scene tag will result in failure and errors.

The following Taggable entity types may be used as a destination, attempting to use a different type as the destination will result in failure and errors.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Positioning

This field only appears if a tile is directly targeted or a Tag is being used. It allows you select where the token will be moved to within the destination tile. If your destination is a Tagged token, this field does nothing.

* Random Within
* Center
* Relative to Entry
  * If the token enters the moving tile in the upper left corner, it will move to the upper left corner of the destination tile.
  * This isn't perfect; depending on your tile size, grid size, and whether `Snap to Grid` is on, it may be off slightly.

## Snap to Grid

[[https://github.com/ironmonk88/monks-module-wiki/blob/13fcef3d1668c071adb7f7b638d4e260899d4aaf/MATT/Snap_to_Grid.png]]

## Duration

How long the movement animation takes to finish; leave it blank or set to 0 to use your world's default movement speed.

## Speed

Overridden if you have a `duration` set; the movement will be this many grid units per second.

## Trigger Tiles While Moving

Turn this on to have a moved token trigger further tiles along the path.

## Notes

* Moving things such as tiles that players don't normally have access to requires a Gamemaster level user logged in.
* Subsequent actions run automatically after the movement is triggered. If you need them to wait until the token reaches their destination, follow this action with a [[Delay Actions|MATT-Delay Actions]].
* Moving a tile with enter, exit, or movement triggers onto stationary tokens will **not** trigger the tile being moved. The tile is entering their space, they aren't interacting with it.
* Moving tiles is calculated using their center point; moving tokens are calculated using upper-left corner. Adjust accordingly.
* Prior to V13, this action did not respect walls, as the GM moving tokens by hand also did not. As of V13, Foundry has added the default option of having GM movement respect walls, and it was decided this action also would follow this, to prevent unintentional spoiling of things meant to be behind the fog of war. You can use multiple move actions separated by a [[Delay|MATT-Delay Actions]] to follow the path to the destination, or use [[Teleport|MATT-Teleport]].
* Core Foundry only has a movement animation for tokens; this module also adds an animation for tiles moved from this action. All other placeables will not be animated.

# Page Last Updated
* Foundry 13.450
* MATT 13.05