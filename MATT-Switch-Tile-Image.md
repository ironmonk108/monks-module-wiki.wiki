# Switch Tile Image

Switches the current image on the target tile to another of it's stored images; see [[Tile Images|Tile-Configuration-Window#images-tab]].

# [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly switch a tile's image.

* [[Tiles|Core-Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to switch the image on the tile itself.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to switch the image on all tiles with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

## Change To
* Any number corresponding to an image from the [[images tab|Tile-Configuration-Window#images-tab]] of the targeted tile.
* `first`
* `last`
* `next`
* `previous`
* `other` -Same as `random`, but it won't pick the same image twice in a row.
* `random`
* Accepts [[Handlebar Expression|MATT-Handlebar Expressions]] values to swap to an image whose number matches that value.
* Accepts [[dice notation|Core-Dice]] and math, `[[/r 1d6]]` or `[[/1d4+1]]`.
* Accepts a range of numbers, `3-5`; one will be randomly picked.
* Accepts an array of numbers, `1, 2, 3, 7, 42`; one will be randomly picked.

## Transition

An effect to be applied during the image swap. 

$\color{red}{\textsf{Important}}$ Please stop using transitions. See `Known Issues` below.

* None
* Blur (Blur's effect extends beyond its tile border)
* Fade
* Slide Left
* Slide Up
* Slide Right
* Slide Down
* Slide Random
* Bump Left
* Bump Up
* Bump Right
* Bump Down
* Bump Random

[[https://github.com/ironmonk88/monks-module-wiki/blob/b7189c936d866dafc1d311ec57515cd937382590/MATT/Actions/Switch_Tile_Image/Switch_Tile_Image_Transitions.gif]]

## Duration

How long it takes to complete one loop of the transition effect, in seconds.

## Loops

How many times to repeat the transition effect. When using `next`, `previous`, or `random`, it will switch images for each loop performed.

## $\color{red}{\textsf{Known Issues}}$

* There is a long list of issues with transitions since V10. [[https://github.com/ironmonk88/monks-active-tiles/issues/847]]

> Seriously, I recommend to just stop using transitions right now. They just cause issues. -Crow

## Notes

* This action only triggers when a Gamemaster-level user is logged in.
* Alternate images are not automatically preloaded. The tile image may temporarily vanish from user's screens whenever a new image is loading depending on their download speed.
  * You can preload the images using the [[Preload Tile Images|MATT-Preload-Tile-Images]] action.
* A second image transition cannot be loaded until a previous one has finished. You may need to [[delay|MATT-Delay Actions]] any subsequent image transitions if you have multiple happening in rapid succession on a tile.

# Sample Tiles That Use This Action

* [[Image Selector\|ST-Image Selector]]
* [[Slot Machine (Basic)\|ST-Slot Machine Basic]]

# Page Last Updated
* Foundry 13.351
* MATT 13.06