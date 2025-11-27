# Trigger Tile

Triggers the targeted tiles.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly trigger a tile.

* [[Tiles|Core-Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to trigger the tile itself.

$\color{red}{\textsf{Warning}}$: This will cause an [[infinite loop|MATT-Infinite Loops]]. Use responsibly.

### Current Tiles

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to trigger the `current tile collection`.

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this trigger all tiles with a Tag matching your Use Tagger settings.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

## Select Entity

Which tokens will be used added to the triggered tile's data.

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly add a token to the triggered tile's data.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to add the triggering token to the triggered tile's data.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to add the tokens within the tile to the triggered tile's data.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to add all player tokens on the scene to the triggered tile's data.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to add the `current token  collection` to the triggered tile's data.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to add all tokens with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings to the triggered tile's data.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Landing

Enter the name of a [[Landing|MATT-Landing]] here that can be used as the starting action thread. This will override any [[automatic Landings|MATT-Landing#automatic-landings]] on the targeted tiles.

## Use Returned Data

Adds any data such as tokens or trigger method to the action thread on the triggering tile. This includes `Stop Remaining Actions` or anything else that cause a stop; if the triggered tile returns a `stop`, the triggering tile will be stopped as well.

$\color{Green}{\textsf{Tip}}$: 
> If your tile just randomly stops at this action and won't run anything past it, just turn this setting off. -Crow

## Allow Disabled

Allows the triggered tile to be triggered even when its disabled. 

## Notes

* Triggering a tile via itself or a secondary tile is not tracked in the history log.
  * If the trigger tile results in an [[infinite loop|MATT-Infinite Loops]] with a token involved, there can be situations where it is tracked.
* Does not trigger deactivated tiles unless the `Allow Disabled` setting is checked.
* $\color{red}{\textsf{Warning}}$: This action can result in [[Infinite Loops|MATT-Infinite Loops]] and crash your Foundry. Use responsibly.

# Sample Tiles That Use This Action

* [[Reset Scene\|ST-Reset Scene]]
* [[Slot Machine (Basic)\|ST-Slot Machine Basic]]

# Page Last Updated
* Foundry 12.330
* MATT 12.01