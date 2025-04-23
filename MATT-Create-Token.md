# Create Token

Creates one or more tokens at the selected locations.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Actors|Core-Actors]] in the directory or within a compendium.
* [[Journals|Core-Journals]] (only MEJ [[Encounters|MEJ-Encounter]]) in the directory or within a compendium.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to create another token of the triggering token's actor.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to create a token for each player's assigned actor.

#### Only Use Active Player Tokens

If `Player Tokens` is selected, this checkbox will appear below. Check it to only create tokens for players that are logged in when the tile is triggered.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

#### Current Actor Collection

Use this following a [[roll table|MATT-Roll table]] action targeting a roll table containing actor entries to create the result.

#### Current Journal Entries Collection

Use this following a [[roll table|MATT-Roll table]] action targeting a roll table containing [[MEJ|Monk's Enhanced Journal]] [[encounter|MEJ-Encounter]] journals to create the tokens contained within the result.

## Select Coordinates

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

You can select a specific location on the game canvas, or select the following entity types on the canvas to use them as the location.

* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]

#### Please Select Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/bdbea6d5d0329e8a7b00a322c1e0696ae2d83c92/MATT/Location_Details/Select_Location.png]]

You can double-click this field to bring up the location details window. You can manually enter coordinates or entity IDs here. The coordinates fields accept [[Handlebar Expressions|MATT-Handlebar Expressions]].

[[https://github.com/ironmonk88/monks-module-wiki/blob/bdbea6d5d0329e8a7b00a322c1e0696ae2d83c92/MATT/Location_Details/Location_Details_Move.png]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to have the tokens created within the tile itself.

### Current Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Using this action following a [[Roll Table|MATT-Roll Table]] action, if the table's result is text entries properly formatted to coordinates, the token will be created at those coordinates. ``{"x": 100, "y": 100}`` will create the token at 100, 100 for example.

[[https://github.com/ironmonk88/monks-module-wiki/blob/9e68cd4620175c9965e536e954f902108c3ff94e/MATT/Actions/Pan_Canvas/Pan_Canvas_from_Roll_Table.png]]

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Creates the token at an entity with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings. If there are multiple entities with identical Tags present, one is randomly selected.

The following Taggable entity types may be used as a destination, attempting to use a different type as the destination will result in failure and errors.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Positioning

This field only appears if a tile is directly targeted or a Tag is being used. It allows you select where the token will be created within the tile.

* Random Within
* Center

## Snap to Grid

[[https://github.com/ironmonk88/monks-module-wiki/blob/49d77f237239ba70a95c4126c3c8050acf21c0d8/MATT/Snap_to_Grid.png]]

## Create Invisible

If checked, tokens will be created hidden from players.

## Avoid Other Tokens at Destination

Prevents created tokens from stacking atop existing tokens. This can place tokens through walls if there is no other available space.

## Notes

* You can create multiple tokens in one action using Monk's Enhanced Journal & Tagger, see [[Encounter|MEJ-Encounter#location-field]].

# Sample Tiles That Use This Action

* [[Ooze Splitter\|ST-Ooze-Splitter]]
* [[Schrödinger's Mimic\|ST-Schrodingers Mimic]]

# Page Last Updated
* Foundry 12.331
* MATT 12.02
* MEJ 12.02