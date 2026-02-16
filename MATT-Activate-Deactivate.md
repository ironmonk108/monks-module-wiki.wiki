[[https://github.com/ironmonk88/monks-module-wiki/blob/e3c14f8f39ccc81061468d4ec77b0c5c7a5b9c1b/MATT/Actions/Activate_Deactivate/Activate_Deactivate_Example.gif]]

# Activate/Deactivate

This action is used to turn on/turn off [[lights|Core-Lights]], [[ambient sounds|Core-Sounds]], and [[tiles|Core-Tiles]].

Use [[Playlist|MATT-Playlist]] to stop sounds from playlists.

Use [[Stop Sounds|MATT-Stop Sounds]] to stop sounds being played by a tile's [[Play Sound File|MATT-Play Sound File]] action.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target an entity; the following entity types are able to be targeted.

* [[Lights|Core-Lights]]
* [[Sounds|Core-Sounds]]
* [[Tiles|Core-Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to deactivate the tile itself (the tile can't activate itself once its deactivated).

### Entities Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to activate or deactivate all entities of the chosen type within the tile.

* Lights
* Sounds
* Tiles

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to activate or deactivate the current action collection.

* Lights
* Sounds
* Tiles

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to activate or deactivate all entities of a valid type with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Lights|Core-Lights]] <sup>Tagger</sup>
* [[Sounds|Core-Sounds]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

## State
* Deactivate
* Activate
* Toggle
* From Previous Action

## Notes

* This action only triggers when a Gamemaster-level user is logged in.
* Deactivating a tile will stop any queued actions from that tile from occurring. 
* Placing a Deactivate in the middle of the actions list will display a red line through any following actions until it reaches a [[Landing|MATT-Landing]]. This is merely cosmetic, to show that the following actions in this action thread will not occur.

[[https://github.com/ironmonk88/monks-module-wiki/blob/e3c14f8f39ccc81061468d4ec77b0c5c7a5b9c1b/MATT/Actions/Activate_Deactivate/Deactivate_Red_Line_Example.png]]

# Sample Tiles That Use This Action

* [[Boss Music\|ST-Boss Music]]
* [[Encounter Logger\|ST-Encounter Logger]]
* [[Footprints\|ST-Footprints]]
* [[Light Switch\|ST-Light Switch]]
* [[Reset Scene\|ST-Reset Scene]]

# Page Last Updated
MATT 11.12