[[https://github.com/ironmonk88/monks-module-wiki/blob/1ff8ff20fbcab584a78bfa1929b3645808cb38bf/MATT/Actions/Ping/Ping_Example.gif]]

# Ping

When triggered, plays a Foundry mouse ping animation at the specified locations.

## Select Coordinates

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

You can select a specific location on the game canvas, or select the following entity types on the canvas to use them as the location.

* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]

#### Please Select Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/1ec449767b72d24a3e80a8c4a6e0e842543aaf5d/MATT/Location_Details/Select_Location.png]]

You can double-click this field to bring up the location details window. You can manually enter coordinates or entity IDs here.

[[https://github.com/ironmonk88/monks-module-wiki/blob/7be1be5cd4c66d1141b0068bfa9341b108355a6a/MATT/Location_Details/Location_Details_Pan_Canvas.png]]

### Use Current View

[[https://github.com/ironmonk88/monks-module-wiki/blob/43591015e040d06d1ceb5af697423411600ed20d/MATT/MATT_Targeting/Use_Current_View.png]]

When used, this button sets the ping coordinates to the center-point of your current view.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/43591015e040d06d1ceb5af697423411600ed20d/MATT/MATT_Targeting/Triggering_Token.png]]

When used, this will ping the canvas at the triggering token.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/43591015e040d06d1ceb5af697423411600ed20d/MATT/MATT_Targeting/Use_Player_Tokens.png]]

When used, this will pan each player's canvas to a token belonging to their assigned actor. Does nothing for the Gamemaster.

### Current Location

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Using this action following a [[Roll Table|MATT-Roll Table]] action, if the table's result is text entries properly formatted to coordinates, the canvas will ping at those coordinates. ``{"x": 100, "y": 100}`` will ping the canvas at 100, 100 for example.

[[https://github.com/ironmonk88/monks-module-wiki/blob/9e68cd4620175c9965e536e954f902108c3ff94e/MATT/Actions/Pan_Canvas/Pan_Canvas_from_Roll_Table.png]]

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Pings the canvas on any valid entity with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings. 

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Ping Style

* Pulse
* Alert
* Chevron
* Arrow

## For

Who sees the ping.

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to have them see the ping.

## Notes

# Sample Tiles That Use This Action

# Page Last Updated

* MATT 11.12