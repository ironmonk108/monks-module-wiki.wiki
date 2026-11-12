# Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/70433ca61af707f17ceec3c3ac04a913e2cc5709/MATT/Use_Tagger/Use_Tagger.png]]

By having [[Tagger|https://foundryvtt.com/packages/tagger]] installed and active, MATT allows the inputting of Tags as the target of actions; see [[Tagger's|https://foundryvtt.com/packages/tagger]] documentation for how to add Tags to entities. Any entities of valid types for that particular action with matching Tags will be affected.

Targeting a Tag will add a new icon to the action list for that action, to show that it's targeting a Tag instead of directly targeting a Tagged entity. Directly targeting something will display the first Tag on that entity in the action list, instead of displaying the random ID of it.

[[https://github.com/ironmonk88/monks-module-wiki/blob/40897409ac9846d52a435c3623cdb9485f4325ae/MATT/Use_Tagger/Use_Tagger_Action_List.png]]
* First Activate directly targets another tile that has no Tag; that tile's random ID is displayed.
* Second Activate directly targets another tile that has the `Pressure Plate` Tag; the first Tag name is displayed.
* Third Activate targets all Entities with the `Pressure Plate` Tag that can be Activated; the Tag name and Tag symbol is displayed.

### Checkbox Button

Converts `{#}` to it's proper number using Tagger Rules (see below).

## Enter Tag Name

Type your tags here; separate multiples using commas. Tag names need to match *exactly* on the entity or entities you're intending to be targeting.

### Tagger Rules 
* `Tag Name {#}` The `{#}` gets gets replaced with a unique number, and the number depends on how many other objects in the scene also have that tag. Use this with prefabs to create actions that automatically increment when they are created on a scene using [[Token Attacher|https://foundryvtt.com/packages/token-attacher/]]. See Baileywiki's video [[here|https://www.youtube.com/watch?v=b3wh5n_kMrI]]. These also work on [[tile templates|MATT-Tile Templates]], though the functionality is limited there since the Tag isn't going to be created on any corresponding targets.
* `{id}` The `{id}` gets replaced with a unique ID.

### Handlebar Expressions

~~Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]]~~.

## Match

* ``Any Term`` It will target any entity with just one of the specified tags.
* ``Every Term`` It will target any entity that has all of those tags.
* ``Exactly Those Terms`` It will target any entity that has all of those tags, and no other tags.

## Scene

The dropdown list will be populated with all the scenes currently in your world, along with Active Scene & All Scenes.

### Active Scene

It will search the scene the **Gamemaster is on** for entities that match your input.

This does not mean the currently Activated Scene; the name here is a bit of a misnomer.

### All Scenes

It will attempt to search all scenes for entities that match your input.

## Notes

* Using Tags will allow action targets to still work after copying a scene or moving it between worlds. Any actions that don't accept Tags, unfortunately, will need to be manually fixed unless you use [[Scene Packer|https://foundryvtt.com/packages/scene-packer]] or a core Adventure pack.
* If you're frequently using this cross-scene, it would be wise to keep a list of your frequently used Tags.

# Page Last Updated
* Foundry 14.365
* MATT 14.01
* Tagger 1.4.5