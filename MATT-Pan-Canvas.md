# Start Encounter

This action acts as a combination of [[Create Token|MATT-Create Token]], [[Select Monsters From Encounter|MATT-Select Monsters From Encounter]], and optionally, [[Add to Combat|MATT-Add to Combat]].

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Journals]] in the directory or within a compendium.

### Current Journals

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Using this action following a [[Roll Table|MATT-Roll Table]] action, if the table's result is an Encounter, it will be selected.

[[https://github.com/ironmonk88/monks-module-wiki/blob/f6ab6f62619939aa642cea1f004cbd53843659ec/MATT/Actions_Other_Modules/Start_Encounter/Start_Encounter_from_Roll_Table.png]]

## Select Coordinates

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

You can select a specific location on the game canvas, or select the following entity types on the canvas to use them as the location.

* [[Tiles]]
* [[Tokens]]

#### Please Select Location

You can double-click this field to bring up the location details window. You can manually enter coordinates or entity IDs here.

[[https://github.com/ironmonk88/monks-module-wiki/blob/f6ab6f62619939aa642cea1f004cbd53843659ec/MATT/Location_Details/Location_Details.png]]

### Use Current View

[[https://github.com/ironmonk88/monks-module-wiki/blob/43591015e040d06d1ceb5af697423411600ed20d/MATT/MATT_Targeting/Use_Current_View.png]]

When used, this button sets the Pan Canvas to your current view position and zoom level.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/43591015e040d06d1ceb5af697423411600ed20d/MATT/MATT_Targeting/Triggering_Token.png]]

When used, this will pan the canvas to the triggering token.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/43591015e040d06d1ceb5af697423411600ed20d/MATT/MATT_Targeting/Use_Player_Tokens.png]]

When used, this will pan the canvas to the first created token belonging to each player's assigned actor. Does nothing for the Gamemaster.

### Current Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Using this action following a [[Roll Table|MATT-Roll Table]] action, if the table's result is text entries properly formatted to coordinates, the canvas will pan to those coordinates. ``{"x": 100, "y": 100}`` will pan the canvas to 100, 100 for example.

[[https://github.com/ironmonk88/monks-module-wiki/blob/9e68cd4620175c9965e536e954f902108c3ff94e/MATT/Actions/Pan_Canvas/Pan_Canvas_from_Roll_Table.png]]

## Animate

If checked, the pan the canvas will be animated to that location. If unchecked, the canvas move is instantaneous.

### Duration

How long it takes the animation to reach the destination.

## For

* Everyone
* GM Only
* Players Only
* Triggering Player

## Notes

## Page Last Updated

MATT 10.11