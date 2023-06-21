# Filter Tokens by Distance

Filters tokens based on their location relative to the tile.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly filter a token.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to filter the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to filter all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to filter all player tokens on the scene.

### Current Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to filter the `current token collection`.

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to filter all tokens with a Tag matching your Use Tagger settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Measure

* Inside tile
* Less than
* Within
* Greater than

## Distance

* Grid square
* Pixel

## Measure

* Edge
* Center

## Continue If

* Always
* Any within distance
* All within distance

## Notes

* This filter action has the `Continue If` built in, and does not need to be followed with a [[Check Entity Count|MATT-Check Entity Count]], unlike most other filters. Though if you want a "Not Close Enough" redirect for your triggering player, you will still need one.
* This does **not** let tokens trigger a tile by movement from outside the tile borders. 

# Sample Tiles That Use This Action

* [[Random Gravestone Generator\|ST-Random Gravestone Generator]]

# Page Last Updated

MATT 10.21