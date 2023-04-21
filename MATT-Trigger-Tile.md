# Trigger Tile

Triggers the targeted tiles.

## Select Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Tiles]] <sup>Tagger</sup>

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to target the tile itself.

**Warning** This will cause an [[infinite loop|MATT-Infinite Loops]]. Use with caution.

### Current Tiles

[[https://github.com/ironmonk88/monks-module-wiki/blob/f3e7b90a5f763905df86b898d9d2da1873c65781/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to target all entities of a valid type with a matching Tag; see ``Select Tile`` above.

## Select Entity

Which tokens will be used added to the returned data.

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Tokens]] <sup>Tagger</sup>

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

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to target all entities of a valid type with a matching Tag; see ``Select Entity`` above.

## Landing

Enter the name of a [[Landing|MATT-Landing]] here that can be used as the starting action thread. This will override any automatic [[Landings|MATT-Landing]] on the targeted tiles.

## Use Returned Data

Adds any data such as tokens or trigger method to the action thread on the triggered tile.

## Allow Disabled

Allows the triggered tile to be triggered even when its disabled. 

## Notes

* Triggering a tile via itself or a secondary tile is not tracked in the history log.
  * If the trigger tile results in an [[infinite loop|MATT-Infinite Loops]] with a token involved, there can be situations where it is tracked.
* Does not trigger deactivated tiles.

## Page Last Updated

MATT 10.15