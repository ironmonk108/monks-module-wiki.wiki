# Request Roll

Requests a roll from the selected tokens using Flash Token Bar 5E.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly request a roll from a token.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to request a roll from the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to request a roll from all the tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to request a roll from all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to request a roll from the `current token collection`.


## Roll Type

Use this to select the type of roll. The type affects whether `Roll Name` is available below.


## Roll Name

If available, the drop-down contains the various attribute, skill, tool, or generic dice rolls.

## Difficulty Class (DC)

The target number the roll needs to meet or beat to succeed.

## Advantage/Disadvantage

What to roll the requested roll with.

* Normal
* Advantage
* Disadvantage


## Situational Bonus

Accepts an integer modifier to applied to the roll.

## Skip Roll Dialog

If this is checked, it skips the system's dialog prompt.

## Notes

* Requires [[Flash Token Bar 5E|https://foundryvtt.com/packages/flash-rolls-5e]] to be installed and active.
* Any issues with this action should be logged with [[Flash Token Bar 5E|https://foundryvtt.com/packages/flash-rolls-5e]].
* This does not have Tagger integration.
* This does not work with Monk's Tokenbar's [[Redirect Request Results|MATT-Redirect Request Results]].
* This does not accept [[handlebars|MATT-Handlebar Expressions]].

# Page Last Updated
* Foundry 13.351
* MATT 13.05
* Flash Token Bar 5E 1.22.3