[[https://github.com/ironmonk88/monks-module-wiki/blob/04a439cc4aaaa86584682866fd9bb1b5c0196754/MATT/Actions/Elevation/Elevation_Example.gif]]

# Elevation

This action is used to modify the elevation of tokens.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly change the elevation of an entity; the following entity types are able to be targeted.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to change the elevation of the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to change the elevation of all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to change the elevation of all player tokens on the triggering scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to change the elevation of the current tokens collection.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to change the elevation of entities of a valid type with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Value

* Use `+` and `-` to set or modify your elevation. [[Space is Important|MATT-Space is Important]].
  * `+10` will set the elevation to 10, while `+ 10` will increase elevation by 10.

### Conditional Toggling

Toggles the attributes between the values; if the attribute is neither value when triggered, it will turn into the first one here, `10`. 
* `= ({{entity.elevation}} || 0) == 10 ? 20 : 10`

### [[Handlebar Expressions|MATT-Handlebar Expressions]]

* ``{{variable.variablename}}`` Sets or modifies elevation an amount equal to a stored [[variable|MATT-Variable]].

## Notes
* $\color{red}{\textsf{Important}}$: If this action fails and you receive a message about token collision from this action, that is the Levels module interfering, and as such, you will need to debug it with that module's documentation.

# Page Last Updated
* Foundry 13.450
* MATT 13.05