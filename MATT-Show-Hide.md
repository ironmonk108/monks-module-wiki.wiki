[[https://github.com/ironmonk88/monks-module-wiki/blob/9abab48eb727c9d6bc8476810472ab3bd91dfc32/MATT/Actions/Show_Hide/Show_Hide_Example.gif]]

# Show/Hide

Changes visibility of the selected entities.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.


* [[Drawings]] <sup>Tagger</sup>
* [[Templates|Core-Templates]] <sup>Tagger</sup>
* [[Tiles]] <sup>Tagger</sup>
* [[Tokens]] <sup>Tagger</sup>

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to show or hide the tile itself.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to select the triggering token as the action's target

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to select all tokens within the triggering tile as the action's target.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to select all player tokens on the scene as the action's target.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to target the current action collection.

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to target all entities of a valid type with a matching Tag; see ``Select Entity`` above.

## State
* Show
* Hide
* Toggle

## Fade
How long it takes to fade in/out. Set to 0 for instantaneous.

## Notes

* This action only triggers when a Gamemaster-level user is logged in.
* Technically lights & sounds use attribute `hidden` to control whether they're on or not. MATT does some stuff behind the scenes to target them with [[Activate/Deactivate|MATT-Activate Deactivate]] instead.
* The issue with ``Fade`` is known.

## Page Last Updated

MATT 10.13