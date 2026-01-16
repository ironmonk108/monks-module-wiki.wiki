# Loop Through Entities

Loops the `current action collection` through a set of actions one at a time; this is useful if you need to have a different random outcome for each entity.

## Name

The name of the [[Landing|MATT-Landing]] to have the loop start at. Spaces, symbols, and capitalization all must match.

This field accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].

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

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to loop the current action collection through the action thread.

By default this starts on `Current Tokens`. Click the button again to have the dropdown appear to select other collections.

* Current [[Actors|Core-Actors]] Collection
* Current [[Drawings|Core-Drawings]] Collection
* Current [[Items|Core-Items]] Collection
* Current [[Journals|Core-Journals]] Collection
* Current [[Macros|Core-Macros]] Collection
* Current [[Scenes|Core-Scenes]] Collection
* Current [[Tiles|Core-Tiles]] Collection
* Current [[Tokens|Core-Tokens]] Collection 
* Current [[Walls|Core-Walls]] Collection 
* Current [[Users|Core-Users]] Collection 

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to loop all Tagged entities matching your [[Use Tagger|MATT-Use Tagger]] settings through the action thread.

* [[Drawings|Core-Drawings]] <sup>Tagger</sup>
* [[Lights|Core-Lights]] <sup>Tagger</sup>
* [[Notes|Core-Notes]] <sup>Tagger</sup>
* [[Sounds|Core-Sounds]] <sup>Tagger</sup>
* [[Templates|Core-Templates]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>
* [[Walls|Core-Walls]] <sup>Tagger</sup>

## Resume After Limit

An optional [[Landing|MATT-Landing]]; this thread will run after the loop thread is completed (but not any new threads that may result from that loop). Spaces, symbols, and capitalization must match.

If this field is blank, the action thread simply stops here when the loop has finished running.

This field accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].

## Notes

* $\color{red}{\textsf{Warning}}$: This action can result in [[Infinite Loops|MATT-Infinite Loops]] and crash your Foundry. Use responsibly.

# Sample Tiles That Use This Action

* [[Split the Party Trap\|ST-Split the Party Trap]]

# Page Last Updated
* Foundry 12.331
* MATT 12.02