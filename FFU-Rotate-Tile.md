# Rotate Tile

Rotates one or more tiles to an absolute angle or by a relative amount, featuring smooth animation across the 0°/360° boundary.

> This is FoundryFan's fix for the rotation bug that occurs with the normal [[Rotation|MATT-Rotation]] action. -Crow

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly rotate an entity; the following entity types are able to be targeted.

* [[Tiles|Core-Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to rotate the tile itself.

### Current Tiles

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to rotate the `current tile collection`.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to rotate all entities of a valid type with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

## Rotation

* **Absolute Rotation**: Enter a target number (e.g., `90`, `+100`, `-90`). The `+` is optional here.
* **Relative Rotation**: Prefix with a `+` or `-` sign and a **`space`** to rotate relative to current rotation (e.g., `+ 45`, `- 90`, `+ 720`).
  * The [[Space is Important|MATT-Space is Important]].
* Accepts [[Dice Notation|Core-Dice]] to rotate a random amount. `+ [[1d6]]`
* Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]] to rotate an amount equal to a stored [[variable|MATT-Variable]]. ``+ {{variable.valuename}}`` 
* Accepts ternary operator to toggle between two values, `10` and `20` in the following example: `= ({{entity.rotation}} || 0) == 10 ? 20 : 10`
* Accepts clamp function; `= Math.clamp(({{entity.rotation}} + 10), 150, 200)`.

## Duration

The total time in seconds for the rotation animation to complete.

* Default is `5` seconds.
* Set to `0` for an instantaneous snap rotation.

## Notes

* [[Alter|MATT-Alter]] can also be used to rotate an entity without a rotation animation.
* Requires [[FoundryFan Utilities|https://github.com/FlyingFree333/FoundryFan-Utilities]] to be installed and active.
* Any issues with this action should be logged with [[FoundryFan Utilities|https://github.com/FlyingFree333/FoundryFan-Utilities]].

# Page Last Updated
* Foundry 13.360
* MATT 13.06
* FoundryFan Utilities 1.5.0