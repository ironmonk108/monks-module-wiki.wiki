# Alter Tag

This actions adds a [[Tagger|https://foundryvtt.com/packages/tagger]] Tag to the selected entities.

## [[Select Entity|MATT-Select Entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Drawings]] <sup>Tagger</sup>
* [[Lights]] <sup>Tagger</sup>
* [[Notes]] <sup>Tagger</sup>
* [[Sounds]] <sup>Tagger</sup>
* [[Tiles]] <sup>Tagger</sup>
* [[Tokens]] <sup>Tagger</sup>
* [[Walls]] <sup>Tagger</sup>

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to Tag the tile itself.

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to Tag all entities of a valid type with a matching Tag; see ``Select Entity`` above.

## Tag Name

The name of the Tag to be modified.

### Handlebar Expressions

This action accepts handlebar expressions, which can be used as or to modify the Tag.

* ``{tile._id}}`` Uses the ID of the triggered tile as the Tag.

## State

* Add
* Remove
* Toggle

## Notes

* Requires [[Tagger|https://foundryvtt.com/packages/tagger]] to be installed and active.
* This action was ``Add Tag`` prior to MATT 10.11.

## Page Last Updated
MATT 10.11