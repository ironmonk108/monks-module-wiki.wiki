# Roll Table

Rolls from the selected table when triggered. 

## [[Roll Modes|https://foundryvtt.com/article/dice/]]

Who can see the roll.

## Select Roll Table

The dropdown list will be populated with all the tables in your current world and from within any active compendiums.

## Quantity

How many times to roll. Leave it blank to use the table's quantity.

* Accepts [[handlebar expressions|MATT-Handlebar Expressions]].
* $\color{yellow}{\textsf{Warning}}$: Currently, when setting this to blank, it will be set back to 1 the next time this action is configured and must be set to blank again.

## Add Chat Message

Creates a chat card with the roll table results.

## Reset When All Used

Clear the ``Drawn Status`` from the table's contents when all results have been used. Displays a warning if the setting is off and all results have been drawn.

## Roll Dice if Required

Rolls any dice required in the results of a roll table roll.

Example of an [[Add Item|MATT-Add Item]] that adds the rolled currency if it is formatted properly in the result's description. `{"gp":"1d33"}` is the format for D&D 5th Edition.

[[https://github.com/ironmonk108/monks-module-wiki/blob/e92c38617db5d708513f436679064d67e80cab83/MATT/Actions/Add_Item/Add_Currency_From_Roll_Table.png]]

## Notes

* By following this action, many other actions can use ``Current Action Collection`` as their target to use the result of the roll table.
* Many actions can use the [[handlebar expression|MATT-Handlebar Expressions]] `{{{value.results.[0].name}}}` to use the name of a result of a roll table as a value or string, if possible.
* Rolltable's `Draw With Replacement` setting does not work when the table is rolled from inside a compendium. If you want to avoid duplicates, use a table inside your world.


# Sample Tiles That Use This Action

* [[Random Gravestone Generator\|ST-Random Gravestone Generator]]
* [[Random NPC Dialog\|ST-Random NPC Dialog]]
* [[Randomized Actions\|ST-Randomized Actions]]
* [[Split the Party Trap\|ST-Split the Party Trap]]

# Page Last Updated
* Foundry 13.350
* MATT 13.05