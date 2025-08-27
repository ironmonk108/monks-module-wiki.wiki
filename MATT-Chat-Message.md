[[https://github.com/ironmonk88/monks-module-wiki/blob/f0adf9e78b2da4e873e77e0694b978af86048fa3/MATT/Actions/Chat_Message/Chat_Message_Text_Comparison.png]]

# Chat Message

Sends a pre-written message to the chat window or runs a chat command.

## Flavor 

Text that appears above the main body of text. Not affected by the `Language` setting below.

## Text

Main body of text to be shown.

* Accepts roll commands, `/r 1d20` and inline [[dice notation|Core-Dice]]; `[[/r 1d20]]`.

### [[Handlebar Expressions|MATT-Handlebar Expressions]]

Both the flavor & text fields accept handlebar expressions, which can be used to customize the message based on existing data.

* ``{{actor.name}}`` Sends the name of the actor of the current token to the message.
* ``{{scene.name}}`` Sends the name of the scene to the message.
* ``{{token.name}}`` Sends the name of the triggering token to the message.
* ``{{user.name}}`` Sends the name of the triggering user to the message.
* ``{{{value.results.[0].name}}}`` If used following an [[Add Item|MATT-Add Item]] action, it will send the item name to the message.
* ``{{{value.results.[0].description}}}`` If used following a [[Roll Table|MATT-Roll Table]] action, it will use the result's description if it was a text entry for the chat message; see the [[Random NPC Dialog|ST-Random-NPC-Dialog]] sample tile.
* ``{{variable.valuename}}`` Displays a stored [[variable|MATT-Variable]].

### HTML

Both the flavor & text fields accept HTML formatting.

* `<p>text here</p>` Defines a paragraph. [[https://www.w3schools.com/tags/tag_p.asp]]

## Speaker

If no specific speaker is selected and this is triggered with no tokens, the Gamemaster will the chat message's speaker.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly select a token as the speaker.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Select this to use the triggering token as the speaker.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Select this to use the current token collection as the speaker.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Select this to use one or more tokens with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings to be the speaker(s).

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## In Character

Out of character uses your player color; in character is gray.

## Chat Bubble

Displays a chat bubble of the entered text (not ``Flavor Text``) next to the selected token.

* Chat Message & Chat Bubble
* Chat Message Only
* Chat Bubble Only

## For

This sets the privacy level of the chat message and who can see it.

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to have them receive the chat message.


## Language

Having [[Polyglot|https://foundryvtt.com/packages/polyglot]] installed and active adds this dropdown; it will be populated by a list of languages in your world's settings. Leave it blank to have it visible regardless of language.

## Notes

* This action continues to store its text information when swapped into another action, even if that action does not contain a text field. It's recommended just deleting this action instead if you need to replace it with something else to help keep data sizes down.

# Sample Tiles That Use This Action

* [[Random NPC Dialog\|ST-Random NPC Dialog]]

# Page Last Updated
* Foundry 13.347
* MATT 13.05