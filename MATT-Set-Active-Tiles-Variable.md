# Set Active Tiles Variable

Sets the name and value of a [[variable|MATT-Variable]] that can be referenced with the [[Alter|MATT-Alter]] action or other actions that accept handlebar notation. 

The variable set can be referenced with `{{variable.valuename}}`, replacing `valuename` with the name entered.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to target the tile itself.

## Variable Name

The name of the variable to be stored in the tile and referenced.

## Value

The value of the variable to be stored. 

### Handlebar Expressions

This field accepts handlebar expressions. You will need to include the source of the attribute in the handlebar expression; for example, setting a variable to be the triggering token's image would be ``{{token.texture.src}}``, while setting the variable to be the tile's image would be ``{{tile.texture.src}}``.


## Page Last Updated
MATT 10.14