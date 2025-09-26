[[https://github.com/ironmonk88/monks-module-wiki/blob/9abab48eb727c9d6bc8476810472ab3bd91dfc32/MATT/Actions/Show_Hide/Show_Hide_Example.gif]]

# Show/Hide

Changes visibility of the selected entities.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly show or hide an entity; the following entity types are able to be targeted.

* [[Drawings|Core-Drawings]]
* [[Templates|Core-Templates]]
* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to show or hide the tile itself.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to show or hide the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to show or hide all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to show or hide all player tokens on the scene.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to show or hide the current action collection. By default this starts on `Current Tokens`. Click the button again to have the dropdown appear to select other collections.

* Current [[Drawings|Core-Drawings]] Collection
* Current [[Tiles|Core-Tiles]] Collection
* Current [[Tokens|Core-Tokens]] Collection 

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this show or hide all valid entities with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Drawings|Core-Drawings]] <sup>Tagger</sup>
* [[Templates|Core-Templates]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## State
* Show
* Hide
* Toggle

## Fade
How long it takes to fade in/out. Set to 0 for instantaneous. Fade does not work on drawings/templates.

## Notes

* This action only triggers when a Gamemaster-level user is logged in.
* Technically lights & sounds use the attribute `hidden` to control whether they're on or not. MATT does some stuff behind the scenes to target them with [[Activate/Deactivate|MATT-Activate Deactivate]] instead.
* The issue with ``Fade`` is known.

# Sample Tiles That Use This Action

* [[Footprints\|ST-Footprints]]
* [[Hidden Path\|ST-Hidden Path]]

# Page Last Updated
* Foundry 13.348
* MATT 13.05