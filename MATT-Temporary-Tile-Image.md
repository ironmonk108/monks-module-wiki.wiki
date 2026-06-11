# Temporary Tile Image

Temporarily changes the image of a tile only for specific users; other users still see the original image.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly switch a tile's image.

* [[Tiles|Core-Tiles]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to switch the image on the tile itself.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to switch the image on the `current tile collection`.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to switch the image on all tiles with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>

## Image

Filepath to the temporary image.

This field accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].

Leaving this field empty will restore the original tile image.

## For

Which users see the temporary image.

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to see the temporary image.

## Notes

* Any change, refresh, or canvas redraw will restore the original image.
* Swapping to an animated image will *not* be animated, regardless of the tile's Animation tab settings.
* Use a fully transparent image as the base if you only want specific users to see the transformed image.

# Sample Tiles That Use This Action

* [[UI Button\|ST-UI Button]]

# Page Last Updated
* Foundry 13.351
* MATT 13.06