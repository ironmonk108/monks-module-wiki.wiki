# Loop Through Entities

Loops the `current action collection` through a set of actions one at a time; this is useful if you need to have a different random outcome for each one.

## Name

The landing of the [[Landing|MATT-Landing]] to have the loop start at. Spaces, symbols, and capitalization all must match.

### [[Handlebar Expressions|MATT-Handlebar Expressions]]

* ``{{token.name}}`` jumps to a landing matching the name of the current token.
* `{{{value.text.[0]}}` this can be used with this action following a [[Roll Table|MATT-Roll Table]] action to jump to a landing whose name matches the text result of that table; see the sample tile [[Randomized Actions|ST-Randomized Actions]].
* `{{value.totalPlayers}}` this can be used to go a [[Landing|MATT-Landing]] based on the number of players, see the sample tile [[Reference Player Count|ST-Reference Player Count]].
* `{{variable.valuename}}` can be used to jump to a [[Landing|MATT-Landing]] matching a stored [[Variable|MATT-Variable]] in the tile.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to select a specific entity to be looped through the action thread; the following entity types are able to be targeted.

* [[Tiles|Core-Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to loop this tile through the action thread.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to loop the triggering token through the action thread.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to loop all tokens within the triggering tile through the action thread.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to loop all player tokens on the scene through the action thread.

### Players

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to loop all players through the action thread.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to loop the current action collection through the action thread.

By default this starts on `Current Tokens`. Click the button again to have the dropdown appear to select other collections.

* Current [[Actors|Core-Actors]] Collection
* Current [[Drawings|Core-Drawings]] Collection
* Current [[Items|Core-Items]] Collection
* Current [[Journals|Core-Journals]] Collection
* Current [[Macros|Core-Macros]] Collection
* Current [[Scenes|Core-Scenes]] Collection
* Current [[Tiles|Core-Tiles]] Collection
  * Use this if you're [[filtering an attribute|MATT-Filter by Attributes]] on tiles.
* Current [[Tokens|Core-Tokens]] Collection 
  * 95% of the time, ``Current Tokens`` is what you'll want to leave this on.
* Current [[Walls|Core-Walls]] Collection 
  * This one can be used with [[door triggers|MATT-Triggering a Tile via Door]] for various effects.
* Current [[Users|Core-Users]] Collection 

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to add all Tagged entities matching your [[Use Tagger|MATT-Use Tagger]] settings to the `Current Action Collection`.

* [[Drawings|Core-Drawings]] <sup>Tagger</sup>
* [[Lights|Core-Lights]] <sup>Tagger</sup>
* [[Notes|Core-Notes]] <sup>Tagger</sup>
* [[Sounds|Core-Sounds]] <sup>Tagger</sup>
* [[Templates|Core-Templates]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>
* [[Walls|Core-Walls]] <sup>Tagger</sup>


## Resume After Limit

An optional [[Landing|MATT-Landing]]; this thread will run after the loop threads are completed, Spaces, symbols, and capitalization must match.

## Notes

# Sample Tiles That Use This Action

* [[Split the Party Trap\|ST-Split the Party Trap]]

# Page Last Updated
MATT 11.06