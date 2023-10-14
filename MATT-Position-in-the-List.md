# Position in the List

This action is used to limit the current entities in an action thread.

> If you have a bunch of tokens involved and only need something to happen to one of them, add this in. Or if you have a player controlling two tokens at once and they might trigger something with both of them selected like an Add Item that would give both tokens the item without this action. -Crow

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target an entity; the following entity types are able to be targeted.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to select the triggering token as the action's target

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to select all tokens within the triggering tile as the action's target.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to select all player tokens on the scene as the action's target.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

* [[Actors|Core-Actors]] 
* [[Drawings|Core-Drawings]]
* [[Items|Core-Items]]
* [[Journals|Core-Journals]]
* [[Macros|Core-Macros]]
* Rolls
* [[Scenes|Core-Scenes]]
* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]
* [[Walls|Core-Walls]]

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to select select an entity from among entities that exist with this Tag according to your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Position

* first
* last
* random
* min
* max

## Reset Collection

Clears the `current action collection` after the entity is selected from it.

## Notes

# Page Last Updated

MATT 11.11