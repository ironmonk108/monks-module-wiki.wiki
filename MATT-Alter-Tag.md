# Alter Tag

This actions adds, removes, or toggles a [[Tagger|https://foundryvtt.com/packages/tagger]] Tag on the selected entities.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly alter a Tag on an entity; the following entity types are able to be targeted.

* [[Drawings|Core-Drawings]]
* [[Lights|Core-Lights]]
* [[Notes|Core-Notes]]
* [[Sounds|Core-Sounds]] 
* [[Templates|Core-Templates]]
* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]
* [[Walls|Core-Walls]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to alter a Tag on the tile itself.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to alter a Tag on the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to Tag all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to alter a Tag on all player tokens on the scene.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to alter a Tag on the the `current action collection`.

* Current [[Drawings|Core-Drawings]] Collection
* Current [[Lights|Core-Lights]] Collection 
* Current [[Notes|Core-Notes]] Collection 
* Current [[Sounds|Core-Sounds]] Collection 
* Current [[Tiles|Core-Tiles]] Collection
* Current [[Tokens|Core-Tokens]] Collection
* Current [[Walls|Core-Walls]] Collection

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to alter a Tag on all entities that have a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Drawings|Core-Drawings]] <sup>Tagger</sup>
* [[Lights|Core-Lights]] <sup>Tagger</sup>
* [[Notes|Core-Notes]] <sup>Tagger</sup>
* [[Sounds|Core-Sounds]] <sup>Tagger</sup>
* [[Templates|Core-Templates]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>
* [[Walls|Core-Walls]] <sup>Tagger</sup>

## Tag Name

The name of the Tag to be modified.

### Handlebar Expressions

This field accepts [[handlebar expressions|MATT-Handlebar Expressions]].

* ``{{tile._id}}`` Uses the ID of the triggered tile as the Tag.

### Tagger Rules 

* `Tag Name {#}` The `{#}` gets gets replaced with a unique number, and the number depends on how many other objects in the scene also has that tag. Use this with prefabs to create actions that automatically increment when they are created on a scene using [[Token Attacher|https://foundryvtt.com/packages/token-attacher/]]. See Baileywiki's video [[here|https://www.youtube.com/watch?v=b3wh5n_kMrI]]. These also work on [[tile templates|MATT-Tile Templates]], though the functionality is limited there since the Tag isn't going to be created on any corresponding targets.
* `{id}` The `{id}` gets replaced with a unique ID.

## State

* Add
* Remove
* Toggle

## Notes

* Requires [[Tagger|https://foundryvtt.com/packages/tagger]] to be installed and active.
* This action was ``Add Tag`` prior to MATT 10.11.

# Sample Tiles That Use This Action

* [[Ooze Splitter\|ST-Ooze-Splitter]]

# Page Last Updated
MATT 11.24