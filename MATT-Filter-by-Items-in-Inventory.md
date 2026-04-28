# Filter by Items In Inventory

Filters tokens by items in their inventory

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly filter a token.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to filter the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to filter all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to filter all player tokens on the scene.

### Current Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to filter the `current token collection`.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to filter all tokens with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Item

Put the **exact** name of the item you want checked here. 
* Capitalization does not matter.
* Spaces do matter, but this action will trim any leading or trailing spaces.
* It checks all tabs on the character sheet, such `Spellbook` or `Features` tabs.

### Wildcards

Appending or prepending the name with a `*` will search for any items with a partial name match.

[[https://github.com/ironmonk88/monks-module-wiki/blob/295cf232515b26b7eb28cd335e32e72722d7284c/MATT/Filters/Filter_by_Items_in_Inventory/Filter_by_Items_Wildcard.png]]

In the above example, any of the `Thieves' Tools` available will pass the check.

## Item Count

[[https://github.com/ironmonk88/monks-module-wiki/blob/952f3b1b501f77318339a8ac21589a26a44e6f63/MATT/Filters/Filter_by_Items_in_Inventory/Filter_by_Items_Item_Count.png]]

Required number of that item. This counts the number of the specified item in inventory, **not** the quantity field, as each system handles quantity differently.

* `< > =` are all operators that can be used to tune your tile trigger.
  * `≤ ≥` Do not work, use `>=` and `<=`.

## Item Quantity (D&D 5th Edition Only)

[[https://github.com/ironmonk88/monks-module-wiki/blob/952f3b1b501f77318339a8ac21589a26a44e6f63/MATT/Filters/Filter_by_Items_in_Inventory/Filter_by_Items_Item_Quantity.png]]

Optional; a required quantity of that item in the quantity field (i.e. a stack of 10).

* `< > =` are all operators that can be used to tune your tile trigger.
  * `≤ ≥` Do not work, use `>=` and `<=`.

## Notes

* **Pathfinder 2E**: Unidentified items are checked using their mystified name, not their base name.
* If your system has a method of creating items using a method other than the item directory, any items created using that method currently will not be found by this action.
* A section of filters must be followed in the action list by a [[Check Entity Count|MATT-Check Entity Count]] if you want it to stop/branch action flow based on the results on the check.

[[https://github.com/ironmonk88/monks-module-wiki/blob/952f3b1b501f77318339a8ac21589a26a44e6f63/MATT/Filters/Filter_by_Items_in_Inventory/Filter_by_Items_Example.png]]

# Sample Tiles That Use This Action

* [[Chess Piece Capture\|ST-Chess Piece Capture]]
* [[Item Filter\|ST-Item Filter]]

# Page Last Updated
* Foundry 13.351
* MATT 13.06