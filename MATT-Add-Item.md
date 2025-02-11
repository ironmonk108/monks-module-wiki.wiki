[[https://github.com/ironmonk88/monks-module-wiki/blob/eacdad20d8b760ff7d482642b891c5c5a9662eb8/MATT/Actions/Add_Item/Add_Item_From_Roll_Table_Example.gif]]

# Target

Adds one or more items to a token, and linked actor if available.


## [[Select Entity|MATT-Targeting#select-entity]] #1
 
[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target an entity to receive an item; the following entity types are able to be targeted.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to add the item to the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to add the item to the tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to add the item to all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to add the item to the current token collection.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to add the item to all tokens with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

***

## [[Select Entity|MATT-Targeting#select-entity]] #2

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target an entity; the following entity types are able to be targeted.

* [[Items|Core-Items]] in the directory or within a compendium.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Adds any items from the current action collection to the selected tokens.

#### Items From Roll Table

To do this, add this action following a [[Roll Table|MATT-Roll-Table]] action. If the table's results are items, they will be added to the collection and distributed.

[[https://github.com/ironmonk88/monks-module-wiki/blob/eacdad20d8b760ff7d482642b891c5c5a9662eb8/MATT/Actions/Add_Item/Add_Current_Item_From_Roll_Table.png]]

#### Currency From Roll Table

To do this, add this action following a [[Roll Table|MATT-Roll-Table]] action. If the table's results are text entries formatted ``{"gp":"4d20"}``, they will be added as currency. D&D 5E

[[https://github.com/ironmonk88/monks-module-wiki/blob/0364325481461d0583cbc05932319978b5a02fe1/MATT/Actions/Add_Item/Add_Currency_From_Roll_Table.png]]

## Quantity

Set to blank to use the item's original quantity. If the item is a type that has no quantity field, such as Features or Backgrounds, this field needs to be left blank.

* Accepts [[dice notation|Core-Dice]]; ``[[1d10]]``.
* Accepts [[handlebar expressions|MATT-Handlebar Expressions]]; `variable.arbitraryAmount``.

## Distribution

* Characters get a copy of all items
* Characters get a single item
* All items distributed amongst characters
* Evenly distributed, leftovers are passed on

## Use Player

Routes the Add Item action through the player so they are technically the user adding the item. This can be used with [[Automated Animations|https://foundryvtt.com/packages/autoanimations]] and [[Sequencer|https://foundryvtt.com/packages/sequencer]] to apply animation macros as that player instead of as the GM.

## Notes

* If the module setting `Drop Items on Canvas` is enabled, you can drag items from the directory or a compendium onto the canvas to create a tile that will add the item when triggered; it will be created with the same image as the item.
* This action doesn't work in Starfinder due to their code.
* This action isn't supported in any of the various Build-a-Systems.

# Page Last Updated
* Foundry 12.331
* MATT 12.02