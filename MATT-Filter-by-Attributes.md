# Filter by Attributes

Filters entities by attributes.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Actors]]
* [[Items]]
* [[Tiles]] <sup>Tagger</sup>
* [[Tokens]] <sup>Tagger</sup>
* [[Walls]] <sup>Tagger</sup>

Please note that technically any type of entity on the canvas can be targeted, but any not listed here won't work.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to select the triggering token as the action's target

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to select all tokens within the triggering tile as the action's target.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to select all player tokens on the scene as the action's target.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to target the current tokens as the action's target.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

## Attribute

Put the **exact** name of the attribute to be used here. Capitalization matters.

* The auto-fill is not complete nor always up-to-date. Just type your attribute in manually if it doesn't appear.
* MATT trims out most of the attribute path on supported systems; you just need `attribute` and not `system.actor.attribute` for example.
* Flags on tokens that reference their actor do need to specify that its looking at the actor.
  * Add `actor.` to the front of the datapath for actor flags. Example: `actor.flags.tidy5e-sheet.weight`
* You can use ``{{variable.valuename]]`` to filter by a saved [[Variable|MATT-Variable]]; this only works if the variable's value is actually a `value` (a number). It will not work if it is a `string` (anything else).

### D&D 5th Edition

* Passive perception is `skills.prc.passive`; NOT `skills.per.passive`.

## Value

* `< > =` are all operators that can be used to tune your tile trigger.
  * `≤ ≥` Do not work.
* You need a space between the operators and the value.
* Filtering by a string Requires a equals sign at the start, then use a set of quotation marks around the value to properly filter by it. Example: ``= "name"``. 
  * To filter an array and whether the value exists inside them; don't use an equals sign like you usually would for a string. Example: `"Tag"`

## Notes

* A section of filters must be followed in the action list by a [[Check Entity Count|MATT-Check Entity Count]].

## Page Last Updated

MATT 10.15