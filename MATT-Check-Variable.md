# Check Variable

Checks a [[variable|MATT-Variable]] on the selected tile(s).

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to check the variable on a specific tile.

* [[Tiles|Core-Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to check the variable on the tile itself.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

* Current [[Tiles|Core-Tiles]] Collection

Use this to check the variable on the `current tile collection`.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to check the variable on all tiles with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

## Filter Type

* All
  * Continue if all of the target tiles meet the required value.
* Any
  * Continue if any of the target tiles meet the required value.
* None
  * Continue if none of the target tiles meet the required value.

## Variable Name

Put the **exact** name of the [[Variable|MATT-Variable]] to be used here. Capitalization matters.

This field accepts [[Handlebar Expressions|MATT-Handlebar Expressions]] if your variable name was created using handlebars.

## Value

* You need an operator.
* `< > =` are all operators that can be used to tune your tile trigger: `> 10`.
  * `≤ ≥` Do not work, use `>=` and `<=`: `<= 10`.
* You need a space between the operator and the value: `= 999`.
* Filtering by a string requires a equals sign at the start, then use a set of quotation marks around the value to properly filter by it. Example: ``= "name"``. 
* This field accepts [[Handlebar Expressions|MATT-Handlebar Expressions]]: `= {{variable.foo}}`.
* Accepts the modulo operator: `% 2 == 0`.
* Accepts the inequality operator: `!= 10`.
* A variable that does not exist on the target tile has a value of `null`, not `0`.

## Go To Landing on Fail

Optional: Enter the exact name of a [[Landing|MATT-Landing]] that will be jumped to if the desired count isn't met. If left blank, the action thread will instead stop if the count isn't met.

## Notes

* $\color{red}{\textsf{Warning}}$: This action can result in [[Infinite Loops|MATT-Infinite Loops]] and crash your Foundry. Use responsibly.

# Sample Tiles That Use This Action

* [[Clock|ST-Clock]]
* [[Request Roll, Count Success & Failures|ST-Request-Roll-Count-Success-and-Failures]]

# Page Last Updated
* Foundry 13.351
* MATT 13.06