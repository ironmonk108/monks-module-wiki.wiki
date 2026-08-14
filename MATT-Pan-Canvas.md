# Pan Canvas

When triggered, this will change the canvas view for the selected players.

## Select Coordinates

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

You can select a specific location on the game canvas, or select the following entity types on the canvas to use them as the location.

* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]

#### Please Select Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/1ec449767b72d24a3e80a8c4a6e0e842543aaf5d/MATT/Location_Details/Select_Location.png]]

You can double-click this field to bring up the location details window. You can manually enter coordinates or entity IDs here.

[[https://github.com/ironmonk88/monks-module-wiki/blob/7be1be5cd4c66d1141b0068bfa9341b108355a6a/MATT/Location_Details/Location_Details_Pan_Canvas.png]]

##### X & Y

* Use ``+ 100`` etc to move the token relative to it's current position; [[Space is Important|MATT-Space is Important]].
  * Both the `X` and `Y` fields need to filled out, even if its just ``+ 0``.
  * You can use dice notation to pan a random amount.
  * Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].

### Use Current View

[[https://github.com/ironmonk88/monks-module-wiki/blob/43591015e040d06d1ceb5af697423411600ed20d/MATT/MATT_Targeting/Use_Current_View.png]]

When used, this button sets the Pan Canvas to your current view position and zoom level.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/43591015e040d06d1ceb5af697423411600ed20d/MATT/MATT_Targeting/Triggering_Token.png]]

When used, this will pan the canvas to the triggering token.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/43591015e040d06d1ceb5af697423411600ed20d/MATT/MATT_Targeting/Use_Player_Tokens.png]]

When used, this will pan each player's canvas to a token belonging to their assigned actor. Does nothing for the Gamemaster.

### Current Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Using this action following a [[Roll Table|MATT-Roll Table]] action, if the table's result is text entries properly formatted to coordinates, the canvas will pan to those coordinates. ``{"x": 100, "y": 100}`` will pan the canvas to 100, 100 for example.

[[https://github.com/ironmonk88/monks-module-wiki/blob/9e68cd4620175c9965e536e954f902108c3ff94e/MATT/Actions/Pan_Canvas/Pan_Canvas_from_Roll_Table.png]]

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Pans the canvas to an entity with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings. If there are multiple entities with a valid Tag present, it pans to the newest one. 

## Animate

If checked, the pan canvas will be animated to that location. If unchecked, the canvas move is instantaneous.

### Duration

How long it takes the animation to reach the destination.

## For

Who has their canvas panned.

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to have them have their canvas panned.

## Notes

* Core Foundry automatically plans player level users to one of their owned tokens when they enter a new scene; this overrides the `Initial View Position` in the scene configuration.

# Page Last Updated
* Foundry 14.365
* MATT 14.01