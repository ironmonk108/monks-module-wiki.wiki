[[https://github.com/ironmonk88/monks-module-wiki/blob/4d892fd2ec3cf91dc58dcda3419af18ce1d4d196/MATT/Filters/Position_in_List/Position_in_List_Example.gif]]

# Position in the List

This action is used to limit the current entities in an action thread.
The example above randomly opens or closes one [[Tagged|MATT-Use Tagger]] door each time its triggered.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target an entity; the following entity types are able to be targeted.

> I can't think of any reason to ever use Select Entity with this. -Crow

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to filter the triggering token as the action's target.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to filter all tokens with the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to filter all player tokens on the scene.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to filter the `current action collection`.

* [[Actors|Core-Actors]] 
* [[Drawings|Core-Drawings]]
* [[Items|Core-Items]]
* [[Journals|Core-Journals]]
* [[Macros|Core-Macros]]
* Rolls <sup>(Probably being removed/redone, not documenting how to actually use this yet -Crow)</sup>
* [[Scenes|Core-Scenes]]
* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]
* [[Walls|Core-Walls]]

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to filter entities with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Position

How the entity is chosen from it's array.

* first
* last
* random
* min <sup>(Used with current rolls, see above -Crow)</sup>
* max <sup>(Used with current rolls, see above -Crow)</sup>

## Notes

# Sample Tiles That Use This Action

* [[Shifting Walls\|ST-Shifting Walls]]

# Page Last Updated

* Foundry 12.331
* MATT 12.02