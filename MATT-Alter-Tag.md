# Alter Tag

This actions adds, removes, or toggles a [[Tagger|https://foundryvtt.com/packages/tagger]] Tag on the selected entities.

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

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to Tag the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to Tag all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to Tag all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to Tag the current tokens.

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to Tag all entities of a valid type with a matching Tag; see ``Select Entity`` above.

## Tag Name

The name of the Tag to be modified.

### Tagger Rules

This action accepts [[Tagger's|https://foundryvtt.com/packages/tagger]] Wildcard rules.

* `{#}` The `{#}` gets replaced with an unique number, and the number depends on how many other objects in the scene also has that tag

### Handlebar Expressions

This action accepts handlebar expressions, which can be used as is or to modify the Tag.

* ``{{tile._id}}`` Uses the ID of the triggered tile as the Tag.

## State

* Add
* Remove
* Toggle

## Notes

* Requires [[Tagger|https://foundryvtt.com/packages/tagger]] to be installed and active.
* This action was ``Add Tag`` prior to MATT 10.11.

## Page Last Updated
MATT 10.11