# Tile Animation

Controls the animation on the targeted tiles.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly control the animation on a tile.

* [[Tiles|Core-Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to control the animation on the tile itself.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to control the animation on all tiles with a Tag matching [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

## Animation

What to do with the animation.

* Start
* Pause
* Stop
* Toggle (playing/paused)
* Reset

## Offset

Offsets the animation start by this amount of time, in milliseconds.

## For

Who sees the animation.

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to have them see the animation.

## Notes

* This action only triggers when a Gamemaster-level user is logged in.
* If this action fails when using JB2A assets, you might have likely selected their WEBP preview instead of the actual animation.
* Foundry randomizes the starting frame of tile animations when the scene is loaded. This is not a MATT issue, it is Foundry working as intended. Use the `reset` option above to deal with this.

# Page Last Updated
* Foundry 12.331
* MATT 12.02