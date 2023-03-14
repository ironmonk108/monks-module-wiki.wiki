# Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/70433ca61af707f17ceec3c3ac04a913e2cc5709/MATT/Use_Tagger/Use_Tagger.png]]

Allows the inputting of [[Tagger|https://foundryvtt.com/packages/tagger]] Tags as the target of actions. Any entities of valid types with matching Tags will be affected.

## Enter Tag Tag

Type your tags here; separate multiples using commas. Tag names need to match *exactly* on the entity or entities you're intending to be targeting.

## Match

* ``Any Term`` It will target any entity with just one of the specified tags.
* ``Every Term`` It will target any entity that has all of those tags.
* ``Exactly Those Terms`` It will target any entity that has all of those tags, and no other tags.

## Scene

The dropdown list will be populated with all the scenes currently in your world, along with Active Scene & All Scenes.

### Active Scene

It will search the current scene the tile is on for entities that match your input.

This does not mean the currently Activated Scene; the name here is a bit of a misnomer.

### All Scenes

It will attempt to search all scenes for entities that match your input.

## Notes

* Using Tags will allow action targets to still work after copying a scene or moving it between worlds. Any actions that don't accept Tags, unfortunately, will need to be manually fixed unless you use [[Scene Packer|https://foundryvtt.com/packages/scene-packer]].
* If you're frequently using this cross-scene, it would be wise to keep a list of your frequently used Tags.

## Page Last Updated

MATT 10.12