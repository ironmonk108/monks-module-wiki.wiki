# Play Actor Sound

Plays the sound added to the originating actor of the selected tokens. This is accessed via this button added by [[Monk's Sound Enhancements]].

[[https://github.com/ironmonk88/monks-module-wiki/blob/ecf3ef504bcba4887e5c41782c916e498119d318/Monks_Sound_Enhancement/Actor_Sound/Actor_Sound.png]]

## Select Entity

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

* Targeting a Tag that results in multiple instances of the same sound will result in the sound volume increasing. 
* Targeting a Tag that results in multiple different sounds will queue the sounds in timestamp order of token creation.

## Notes

* Requires [[Monk's Sound Enhancements]] to be installed and active.

# Sample Tiles That Use This Action

* [[Play Actor Sound on Turn\|ST-Play Actor Sound on Turn]]

# Page Last Updated
MATT 10.10