[[https://github.com/ironmonk88/monks-module-wiki/blob/e3c14f8f39ccc81061468d4ec77b0c5c7a5b9c1b/MATT/Actions/Activate_Deactivate/Activate_Deactivate_Example.gif]]

# Activate/Deactivate

This action is used to turn on/turn off [[lights|Lights]], [[sounds|Sounds]], and [[tiles|Tiles]].

## [[Select Entity|MATT-Select Entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Lights]] <sup>Tagger</sup>
* [[Sounds]] <sup>Tagger</sup>
* [[Tiles]] <sup>Tagger</sup>

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to deactivate the tile itself.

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

## State
* Deactivate
* Activate
* Toggle
* From Previous Action

## Notes

* This action only triggers when a Gamemaster-level user is logged in.
* Deactivating a tile will stop any queued actions from that tile from occurring. 
* Placing a Deactivate in the middle of the actions list will display a red line through any following actions until it reaches a [[Landing|MATT-Landing]]. This is merely cosmetic, to show that the following actions in this action thread will not occur.

[[https://github.com/ironmonk88/monks-module-wiki/blob/e3c14f8f39ccc81061468d4ec77b0c5c7a5b9c1b/MATT/Actions/Activate_Deactivate/Deactivate_Red_Line_Example.png]]

## Page Last Updated
MATT 10.10