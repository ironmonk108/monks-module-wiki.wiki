[[https://github.com/ironmonk88/monks-module-wiki/blob/20616dbcacc36c08d73523ed68fb1827a8a7f4dc/MATT/Actions/Rotation/Rotation_Example.gif]]

# Rotation

This action is used rotate entities on the canvas.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly rotate an entity; the following entity types are able to be targeted.

* [[Lights|Core-Lights]]
* [[Tokens|Core-Tokens]]
* [[Tiles|Core-Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to rotate the tile itself.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to rotate the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to rotate all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to rotate all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to rotate the `current token collection`.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to rotate all entities of a valid type with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Lights|Core-Lights]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

## Rotation

* Use `+` and `-` to set or modify your rotation. [[Space is Important|MATT-Space is Important]].
* Accepts [[Dice Notation|Core-Dice]] to rotate a random amount. `+ [[1d6]]`
* Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]] to rotate an amount equal to a stored [[variable|MATT-Variable]]. ``+ {{variable.valuename}}`` 
* Accepts ternary operator to toggle between two values, `10` and `20` in the following example: `= ({{entity.rotation}} || 0) == 10 ? 20 : 10`
* Accepts clamp function; `= Math.clamped(({{entity.rotation}} + 10), 150, 200)`.
* $\color{yellow}{\textsf{Important}}$: Foundry handles rotation by normalizing the value that gets set in rotation before it gets sent to the animation. So if your value is `180` or greater, it will instead animate the rotation in the shortest way possible; the opposite direction that you have set with the operator. A value of `360` will result in no rotation at all.

## Duration

How long it takes to rotate.

## Notes

* [[Alter|MATT-Alter]] can also be used to rotate an entity without a rotation animation.

# Page Last Updated
* Foundry 12.331
* MATT 12.01