# Stop Remaining Actions

Stops any running or queued actions within the current thread on the selected tiles.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to target the tile itself.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to target all Tagged tiles.

## Notes

* Running this from a tile running an infinite loop via another method/action thread will not work; you need to target the looping tile from an external tile with this action. Or just deactivate the looping tile. 

## Page Last Updated

* Foundry 13.351
* MATT 13.06