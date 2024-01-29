[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/Actions/Active_Effect/Active_Effect_Example.gif]]

# Active Effect

This action is used to add or remove conditions on tokens.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target an entity; the following entity types are able to be targeted.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to add or remove conditions on the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to add or remove conditions on all tokens within the tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to add or remove conditions on all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to add or remove conditions on the current token collection.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to add or remove conditions on all tokens with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

[[https://github.com/ironmonk88/monks-module-wiki/blob/72bd96ff384f6a04a51015e5ffe51ed6056a27ac/Misc/Warning.png]]
Toggling an effect using Tagger on a linked actor with multiple tokens on the scene will result in the effect toggling on each token a number of times equal to the number of tokens on the scene, and can **greatly** affect system performance.

[[https://github.com/ironmonk88/monks-module-wiki/blob/d04a75ae8182cf3e0c862214ebdc8e49cc6e7b8f/MATT/Actions/Active_Effect/Active_Effect_Linked_Tokens.gif]]

> Below is an example of 1080 linked tokens, resulting in 1,166,400 condition toggles. It isn't slowed down for the GIF, that was just my frame rate. -Crow

[[https://github.com/ironmonk88/monks-module-wiki/blob/d04a75ae8182cf3e0c862214ebdc8e49cc6e7b8f/MATT/Actions/Active_Effect/Active_Effect_Mishap.gif]]

## Effect

The dropdown will be populated with all effects currently available in your current world.

## Add Effect

* Add
* Remove
* Toggle
* Clear

### Alter Effect 

This field replaces the ``Add Effect`` dropdown if the selected effect is set up to use incrementing levels.

Use `+` or `-` to increase or decrease the level of the effect. [[Space is Important|MATT-Space is Important]].

## Notes

* This action is not [[batchable|MATT-Batching]].
* If this action is targeting an effect that gets deleted or replaced in your system, it will display as ``Unknown Effect`` in the action list & action configuration window.

# Page Last Updated
MATT 11.12