[[https://github.com/ironmonk88/monks-module-wiki/blob/f6ab6f62619939aa642cea1f004cbd53843659ec/MATT/Actions_Other_Modules/Start_Encounter/Start_Encounter_Example.gif]]

# Start Encounter

This action acts as a combination of [[Create Token|MATT-Create Token]], [[Select Monsters From Encounter|MATT-Select Monsters From Encounter]], and optionally, [[Add to Combat|MATT-Add to Combat]].

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Journals|Core-Journals]] in the directory or within a compendium (Only MEJ [[Encounter|MEJ-Encounter]] journals will work).

### Current Journals Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Using this action following a [[Roll Table|MATT-Roll Table]] action, if the table's result is an Encounter, it will be selected.

[[https://github.com/ironmonk88/monks-module-wiki/blob/f6ab6f62619939aa642cea1f004cbd53843659ec/MATT/Actions_Other_Modules/Start_Encounter/Start_Encounter_from_Roll_Table.png]]

## Select Coordinates

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

You can select a specific location on the game canvas, or select the following entity types on the canvas to use them as the location.

* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]

#### Please Select Location

You can double-click this field to bring up the location details window. You can manually enter coordinates or entity IDs here.

[[https://github.com/ironmonk88/monks-module-wiki/blob/f6ab6f62619939aa642cea1f004cbd53843659ec/MATT/Location_Details/Location_Details.png]]

### Current Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Using this action following a [[Roll Table|MATT-Roll Table]] action, if the table's result is text entries properly formatted to coordinates, the tokens will be created at those coordinates. ``{"x": 100, "y": 100}`` will create the tokens at 100, 100 on the canvas for example.

[[https://github.com/ironmonk88/monks-module-wiki/blob/6de756b98c000d9becd1c3f4e6dbb6b78b12acdd/MATT/Actions_Other_Modules/Start_Encounter/Start_Encounter_Current_Location.png]]

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to create the tokens at a Tagged entity of a valid type with a Tag matching your Use Tagger settings. If multiple entities with the same Tag exist, the created tokens will be randomly divided up between them.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>


## Start Combat

If checked, adds the created tokens to the combat tracker.

## Notes

* Requires [[Monk's Enhanced Journal|Monk's-Enhanced-Journal]] to be installed and active.
* You can target non-Encounter journals with this, but it won't do anything.

# Page Last Updated

* MATT 11.7
* MEJ 11.08