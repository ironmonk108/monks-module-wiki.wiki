# Filter by Items In Inventory

Filters tokens by items in their inventory

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target an entity; the following entity types are able to be targeted.

* [[Tokens|Core-Tokens]]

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



* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Item

Put the **exact** name of the item you want checked here. 
* Capitalization does not matter.
* Spaces do matter, but this action will trim any leading or trailing spaces.
* It checks all tabs on the character sheet, such `Spellbook` or `Features` tabs.

## Item Count

[[https://github.com/ironmonk88/monks-module-wiki/blob/952f3b1b501f77318339a8ac21589a26a44e6f63/MATT/Filters/Filter_by_Items_in_Inventory/Filter_by_Items_Item_Count.png]]

Required number of that item. This counts the number of the specified item in inventory, **not** the quantity field, as each system handles quantity differently.

* `< > =` Are all operators that can be used to fine tune your tile trigger. 
  * `≤ ≥` Do not work.

## Item Quantity (D&D 5th Edition Only)

[[https://github.com/ironmonk88/monks-module-wiki/blob/952f3b1b501f77318339a8ac21589a26a44e6f63/MATT/Filters/Filter_by_Items_in_Inventory/Filter_by_Items_Item_Quantity.png]]

Required quantity of that item in the quantity field.

* `< > =` Are all operators that can be used to fine tune your tile trigger. 
  * `≤ ≥` Do not work.

## Notes

* **Pathfinder 2E**: Unidentified items are checked using their mystified name, not their base name.
* If your system has a method of creating items using a method other than the item directory, any items created using that method currently will not be found by this action.
* A section of filters must be following in the action list by a [[Check Entity Count|MATT-Check Entity Count]].

[[https://github.com/ironmonk88/monks-module-wiki/blob/952f3b1b501f77318339a8ac21589a26a44e6f63/MATT/Filters/Filter_by_Items_in_Inventory/Filter_by_Items_Example.png]]

# Sample Tiles That Use This Action

* [[Chess Piece Capture\|ST-Chess Piece Capture]]

# Page Last Updated

MATT 10.12