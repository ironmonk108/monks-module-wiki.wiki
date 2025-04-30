[[https://github.com/ironmonk88/monks-module-wiki/blob/a5ffb84c7d9ddd1d15120f8740c558d75cfc3e8e/MATT/Actions/Scrolling_Text/Scrolling_Text_Example.gif]]

# Scrolling Text

Displays scrolling text above the selected entities.

## Text

This field is for the text that will be displayed.

### [[Handlebar Expressions|MATT-Handlebar Expressions]]

This field accepts handlebar expressions, which can be used to customize the message based on existing data.

* ``{{actor.name}}`` Sends the name of the actor of the current token to the message.
* ``{{scene.name}}`` Sends the name of the scene to the message.
* ``{{token.name}}`` Sends the name of the current token to the message.
* ``{{user.name}}`` Sends the name of the current user to the message.
* ``{{value.items.0.name}}`` If used following an [[Add Item|MATT-Add Item]] action, it will send the item name to the message.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target an entity; the following entity types are able to be targeted.

* [[Drawings|Core-Drawings]]
* [[Lights|Core-Lights]]
* [[Notes|Core-Notes]]
* [[Sounds|Core-Sounds]] 
* [[Templates|Core-Templates]]
* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]
* [[Walls|Core-Walls]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to display scrolling text at this tile's center point.


### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to display scrolling text over the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to display scrolling text over all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to display scrolling text over all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to display scrolling text over the `current token collection.`

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to display scrolling text over all entities of a valid type with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Drawings|Core-Drawings]] <sup>Tagger</sup>
* [[Lights|Core-Lights]] <sup>Tagger</sup>
* [[Notes|Core-Notes]] <sup>Tagger</sup>
* [[Sounds|Core-Sounds]] <sup>Tagger</sup>
* [[Templates|Core-Templates]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>
* [[Walls|Core-Walls]] <sup>Tagger</sup>

## For

Who will see the scrolling text.

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to have them see the scrolling text.

## Duration

How long the text takes to move and fade out.

## Anchor

Starting point of the text.

## Direction

Direction the text will scroll to.

## Notes

* This action continues to store its text information when swapped into another action, even if that action does not contain a text field. It's recommended just deleting this action instead if you need to replace it with something else to help keep data sizes down.
* This action requires the core Foundry setting "Scrolling Status Text" to be enabled.

# Page Last Updated
* Foundry 12.331
* MATT 12.02