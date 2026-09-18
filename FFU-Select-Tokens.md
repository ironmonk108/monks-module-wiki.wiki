# Select Token

Modifies the current token selection on the active canvas (the controlled tokens highlighted with outlines).

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to select a specific token to be modified.

You can also Double-click the entity field to manually enter a comma-separated list of Token IDs.

* [[Tokens|Core-Tokens]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to target the tile itself.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to target the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to target all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to target all player tokens on the scene.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to target the current action collection.

* Current [[Tokens|Core-Tokens]] Collection 

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to target all entities that have a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Operation

Choose how the target tokens should modify the user's active canvas selection:

* **Add to current selections**: Selects the target tokens while keeping currently selected tokens controlled.
* **Replace current selections**: Deselects all currently selected tokens and selects only the target tokens.
* **Remove from current selections**: Deselects the target tokens while leaving other selected tokens controlled.
* **Toggle selections**: Inverts the selection state of the target tokens (unselected tokens become selected, and selected tokens become deselected).

## Notes

* Requires [[FoundryFan Utilities|https://github.com/FlyingFree333/FoundryFan-Utilities]] to be installed and active.
* Requires [[Token Magic FX|https://foundryvtt.com/packages/tokenmagic/]] to be installed and active.
* Any issues with this action should be logged with [[FoundryFan Utilities|https://github.com/FlyingFree333/FoundryFan-Utilities]].
* This action directly updates canvas token control (`canvas.tokens`) and does not overwrite MATT's internal entity collections.


# Page Last Updated
* Foundry 13.360
* MATT 13.06
* FoundryFan Utilities 1.5.0