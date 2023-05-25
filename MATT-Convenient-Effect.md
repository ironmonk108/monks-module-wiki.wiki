[[https://github.com/ironmonk88/monks-module-wiki/blob/f1c54dc554ac4f903d312f8e2e6e20552c70e8d0/MATT/Actions_Other_Modules/Convenient_Effect/Convenient_Effect_Example.gif]]

# Convenient Effect

This action is used to add or remove [[DFreds Convenient Effects|https://foundryvtt.com/packages/dfreds-convenient-effects]].


## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly add or remove an effect on a token.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to add or remove an effect on the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to add or remove an effect on all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to add or remove an effect on all player tokens on the scene.

### Current Token Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to add or remove an effect on the `current token collection`.

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to add or remove an effect on all tokens with a Tag matching your Use Tagger settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

[[https://github.com/ironmonk88/monks-module-wiki/blob/fc9b9615790358da5ea53c18599846368a73f3da/Misc/Warning.png]] Toggling an effect using Tagger on a linked actor with multiple tokens on the scene will result in the effect toggling on each token a number of times equal to the number of tokens on the scene, and can **greatly** affect system performance.

[[https://github.com/ironmonk88/monks-module-wiki/blob/d04a75ae8182cf3e0c862214ebdc8e49cc6e7b8f/MATT/Actions/Active_Effect/Active_Effect_Linked_Tokens.gif]]

Below is an example of 1080 linked tokens, resulting in 1,166,400 condition toggles.

[[https://github.com/ironmonk88/monks-module-wiki/blob/d04a75ae8182cf3e0c862214ebdc8e49cc6e7b8f/MATT/Actions/Active_Effect/Active_Effect_Mishap.gif]]

## Effect

The dropdown will be populated with all convenient effects currently in you world's system.

## Add Effect

* Add
* Remove
* Toggle

## Notes

* Requires [[DFreds Convenient Effects|https://foundryvtt.com/packages/dfreds-convenient-effects]] installed and active.
  * Since [[DFreds Convenient Effects|https://foundryvtt.com/packages/dfreds-convenient-effects]] is for D&D 5th Edition only, so is this action.
* If this action is targeting an effect that gets deleted or replaced in your system, it will display as ``Unknown Effect`` in the action list & action configuration window.

# Page Last Updated
MATT 10.11