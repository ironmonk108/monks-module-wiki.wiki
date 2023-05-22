# Filter by Token Trigger Count

Filters tokens by how many times they've triggered the tile; this is a more advanced version of the `Once Per Token` setting.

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

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to target the current tokens as the action's target.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Token Trigger Count

The number of times the token triggers the tile.

* `< > =` Are all operators that can be used to fine tune your tile trigger. 
  * `≤ ≥` Do not work.

## Notes

* This action requires the `Tile History` setting to be active.
* A section of filters must be following in the action list by a [[Check Entity Count|MATT-Check Entity Count]].

# Page Last Updated

MATT 10.11