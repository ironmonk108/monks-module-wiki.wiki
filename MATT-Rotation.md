[[https://github.com/ironmonk88/monks-module-wiki/blob/20616dbcacc36c08d73523ed68fb1827a8a7f4dc/MATT/Actions/Rotation/Rotation_Example.gif]]

# Rotation

This action is used rotate entities on the canvas.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly rotate an entity; the following entity types are able to be targeted.

* [[Lights|Core-Lights]]
* [[Tokens|Core-Tokens]]
* [[Tiles|Core-Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to target the tile itself.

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

Use this to target all entities of a valid type with a Tag matching your Use Tagger settings.

* [[Lights|Core-Lights]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

## Rotation

Use `+` to increase rotation clockwise, and `-` to decrease rotation counterclockwise (having a space between the operator and the value is not important here, unlike some other actions).

Use a value without an operator to set the rotation to that amount.

[[https://github.com/ironmonk88/monks-module-wiki/blob/a396e92614b2b89f9652c4be58e04f9a370063b8/Misc/Important.png]]

Foundry handles rotation by normalizes the value that gets set in rotation before it gets sent to the animation. So if your value is `181` or greater, it will instead do the opposite direction that you have set with the operator; a value of `360` will result in no rotation at all.

## Notes

# Page Last Updated
MATT 10.15