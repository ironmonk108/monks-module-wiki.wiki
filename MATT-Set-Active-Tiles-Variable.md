# Set Active Tiles Variable

Sets the name and value of a [[variable|MATT-Variable]] that can be referenced in actions that accept handlebar notation, or checked via [[Check Variable|MATT-Check Variable]].

The variable set can be referenced with `{{variable.valuename}}`, replacing `valuename` with the name of the variable.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly set a variable on a tile.

* [[Tiles|Core-Tiles]] 

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to set a variable on the tile itself.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to set a variable on the current tile collection.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to set a variable on all tiles with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

## Variable Name

The name of the variable to be stored in the tile and referenced. Just give it a normal name with no special characters. 

This field accepts [[Handlebar Expressions|MATT-Handlebar Expressions]] for customizable names.

The variable cannot be named the same as other functions that Foundry already uses, such as `combat` unless you enclose it in quotes to make it a string.

### Wildcards

Appending the name with a `*` will update all existing variables with a partial name match.

[[https://github.com/ironmonk88/monks-module-wiki/blob/796af66e074e8bdeae3add30a7ee4335fb94ae7d/MATT/Set_Variable_Examples/Set_Variable_Wildcard.png]]

In the above example, when the tile is triggered, both `test1` and `test2` will be incremented by one.

## Value

The value of the variable to be stored. Values will be stored as an integer if able, and a string if not able. 

* You can use `+` or `-` in front of the value to increment or decrement the value; [[Space is Important|MATT-Space is Important]].
* Use `=` to set a value or string; `= 10` (space does not matter here).
* `_null` will delete that variable from the targeted tiles.
* Accepts inline [[dice notation|Core-Dice]]; `[[/r 1d20]]`.
* To set a variable to `true`, use `= true`. Otherwise it has no way to know if this is a string "true" or an actual true.
* Accepts clamp function; `= Math.clamped(({{entity.rotation}} + 10), 150, 200)`.
* Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].
* Accepts terniary operator; `= ({{variable.whatever}} || 0) == 10 ? 20 : 10`.
  * You need to set the value initially before the terniary will work; IE, set it to `= 10`, run the tile, then change it to the terniary.
* The value cannot be set to another functions that Foundry already uses, such as `combat` unless you enclose it in quotes to make it a string.


## Notes

* A non-existent variable has a value of `null`, not `0`.

# Sample Tiles That Use This Action

* [[Boss Music\|ST-Boss Music]]
* [[Clock|ST-Clock]]
* [[Don't Break the Ice\|ST-Don't-Break-the-Ice]]
* [[Ooze Splitter\|ST-Ooze-Splitter]]
* [[Random Gravestone Generator\|ST-Random Gravestone Generator]]
* [[Request Roll, Count Success & Failures\|ST-Request Roll Count Success and Failures]]

# Page Last Updated
* Foundry 13.347
* MATT 13.03