# Check Entity Count

Depending on how you use this, it can be used to do slightly different things.

* Checks to see if any previous `Filters` are met, and then continues or doesn't based on the result.
  * The various `Filter` actions require this one to be following the filter/group of filters in the action list.
* Counts the number of tokens within the tile.
* Counts the number of entities with a specific [[Use Tagger|MATT-Use Tagger]] Tag.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Drawings]] <sup>Tagger</sup>
* [[Lights]] <sup>Tagger</sup>
* [[Sounds]] <sup>Tagger</sup>
* [[Tiles]] <sup>Tagger</sup>
* [[Tokens]] <sup>Tagger</sup>

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to check whether the triggering token exists.

> There's next to no reason to ever use this. If a player triggered the tile, 99% of the time there's going to be a triggering token. It's main use cases are if you want certain actions to not run if the GM triggers a tile without a token selected. -Crow

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to count the number of tokens within the triggering tile, then continue based on the result.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to count the number of player tokens on the scene, then continue based on the result.

> There's very little reason to ever use this one either. -Crow

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

* Current [[Actors]] Collection
* Current [[Drawings]] Collection
* Current [[Items]] Collection
* Current [[Journals]] Collection
* Current [[Macros]] Collection
* Current [[Scenes]] Collection
* Current [[Tiles]] Collection
  * Use this if you're [[filtering an attribute|MATT-Filter by Attributes]] on tiles.
* Current [[Tokens]] Collection 
  * 95% of the time, ``Current Tokens`` is what you'll want to leave this on.
* Current [[Walls]] Collection 
  * This one can be used with [[door triggers|MATT-Triggering a Tile via Door]] for various effects.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to check whether a Tag exists according to the [[Use Tagger|MATT-Use Tagger]] settings. Counting a Tag will add the Tagger image to the action list to differentiate it from targeting an entity.

[[https://github.com/ironmonk88/monks-module-wiki/blob/9fd21a989875b246bd06656c21aff081f58d8e79/MATT/Filters/Check_Entity_Count/Check_Entity_Count_Tagger.png]]

## Count
* `< > =` Are all operators that can be used to fine tune your tile trigger.
  * `≤ ≥` Do not work.
* You need a space between your operators and the value.
* `{{value.text.[0]}}` can be used with this action following a [[Roll Table|MATT-Roll Table]] action, then continues depending on the result.
* `{{value.totalPlayers}}` can be used with this action and a macro to continue depending on the player count, see [[Reference Player Count|ST-Reference Player Count]].

## If None Exist Go To

Enter the exact name of a [[Landing|MATT-Landing]] that can jumped to if the desired count isn't found.

## Notes

* This action used to display as `Continue if` in the action list; you may still see this in older screenshots or videos.

## Page Last Updated
MATT 10.13