# Transform Actor

Transforms the targeted tokens into the specified actor.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to transform a specific token.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to transform the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to transform all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to transform all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to transform the `current token collection`.

## Target Creature

Leave blank to use FTB5E's dialog prompt; otherwise target either an actor in the sidebar or within a compendium.

## Preset

See [[Transformation|https://github.com/foundryvtt/dnd5e/wiki/Transformation]] for more information.

* Polymorph
* Wildshape
* Appearance Only
* Custom

## Revert Transformation

If checked, this will instead remove the transformation from the targeted tokens.

## Notes

* Requires [[Flash Token Bar 5E|https://foundryvtt.com/packages/flash-rolls-5e]] to be installed and active.
* Any issues with this action should be logged with [[Flash Token Bar 5E|https://foundryvtt.com/packages/flash-rolls-5e]].
* Besides FTB5E providing a cleaner dialog, the transformation system is a D&D 5E system feature.
* This does not have Tagger integration.

# Page Last Updated
* Foundry 13.351
* MATT 13.05
* Flash Token Bar 5E 1.22.3