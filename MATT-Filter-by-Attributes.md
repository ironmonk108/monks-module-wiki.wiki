# Filter by Attributes

Filters entities by stats, attributes & flags.

Use [[Check Variable|MATT-Check Variable]] instead to filter MATT's saved [[variables|MATT-Variable]].

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target an entity; the following entity types are able to be targeted.

* [[Drawings|Core-Drawings]]
* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]], and by extension, [[Actors|Core-Actors]]
* [[Walls|Core-Walls]]

Please note that technically any type of entity on the canvas can be targeted with this action, but any not listed here currently won't work.

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to filter the tile itself.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to filter the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to filter all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to filter all player tokens on the scene.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

* Current [[Actors|Core-Actors]] Collection
* Current [[Items|Core-Items]] Collection
* Current [[Journals|Core-Journals]] Collection
* Current [[Tiles|Core-Tiles]] Collection
* Current [[Tokens|Core-Tokens]] Collection, and by extension, [[Actors|Core-Actors]]
* Current [[Users|Core-Users]] Collection
* Current [[Walls|Core-Walls]] Collection 

Use this to filter the `current action collection`.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to filter all valid entities with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Drawings|Core-Drawings]]
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>
* [[Walls|Core-Walls]] <sup>Tagger</sup>

## Attribute

Put the **exact** datapath of the attribute/stat/flag/(whatever your system calls stuff) to be used here. Capitalization matters.

The various entity type links above contain instructions on finding the datapaths.

* The auto-fill is provided by your system, and may not be correct or up to date. Just manually type it in if it doesn't appear.
* MATT trims out most of the datapath on supported systems; you just need `foo` and not `system.actor.foo` for example.
  * D&D 5e example: normally you would reference passive perception with `system.actor.skills.prc.passive`; with it trimmed it would just be `skills.prc.passive`.
* Flags on tokens that reference their actor **do** need to specify that its looking at the actor.
  * Add `actor.` to the front of the datapath for actor flags. Example: `actor.flags.tidy5e-sheet.weight`
* To filter by a saved [[Variable|MATT-Variable]], use `flags.monks-active-tiles.variables.foo`.
  * You can also instead just use the [[Check Variable|MATT-Check Variable]] action.

### D&D 5th Edition

* Passive perception is `skills.prc.passive`; **not** `skills.per.passive`; that is passive performance.

## Value

* You need an operator unless filtering an array. `= 10`
* `< > =` are all operators that can be used to tune your tile trigger.
  * `≤ ≥` Do not work, use `>=` and `<=`.
* You need a space between the operators and the value. `>= 20`
* Filtering by a string requires a equals sign at the start, then use a set of quotation marks around the value to properly filter by it. Example: `= "name"`. 
  * To filter an array and whether the value exists inside them; don't use an equals sign like you usually would for a string. Example: `"Tag"`
* Accepts inequality operators: `!= "name"`.
* Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].

## Notes

* A section of filters must be followed in the action list by a [[Check Entity Count|MATT-Check Entity Count]].
[[https://github.com/ironmonk88/monks-module-wiki/blob/1d39908cb33f5ddc4cee9dfb1bbff33d0b0c5fc2/MATT/Sample_Tiles/Elevation_Filter/Elevation_Filter.png]]

# Sample Tiles That Use This Action

* [[Boss Music\|ST-Boss Music]]
* [[Combat State Filter|ST-Combat-State-Filter]]
* [[Death Save Script\|ST-Death Save Script]]
* [[Door w/ Open, Closed, and Secret Images\|ST-Door with Open, Closed, and Secret Images]]
* [[Elevation Filter\|ST-Elevation Filter]] 
* [[Encounter Logger\|ST-Encounter Logger]]
* [[Language Filter, D&D 5E\|ST-Language-Filter-DnD-5E]]
* [[Language Filter, PF 2E\|ST-Language-Filter-PF-2E]]
* [[Name Filter\|ST-Name Filter]]
* [[Ooze Splitter\|ST-Ooze-Splitter]]
* [[Passive Skill Filter\|ST-Passive Skill Filter]]
* [[Rotation Puzzle, Basic\|ST-Rotation Puzzle Basic]]
* [[Tag Filter\|ST-Tag Filter]]

# Page Last Updated
* Foundry 13.347
* MATT 13.05