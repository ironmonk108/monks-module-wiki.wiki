# Change Permission

Changes [[permission|https://foundryvtt.com/article/users/]] levels of the selected entity.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Actors|Core-Actors]] in the directory or within a compendium
* [[Items|Core-Items]] in the directory or within a compendium
* [[Journals|Core-Journals]] in the directory.
  * As well as individual Journal pages within a journal.
* [[Scenes|Core-Scenes]] in the directory.
  * Requires [[Monk's Scene Navigation]] installed.
  * ``None`` or ``Observer`` levels only.
* [[Tokens|Core-Tokens]] (and their originating actor)

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to change the permission level for the Current Action Collection.

* [[Actors|Core-Actors]]
* [[Journals|Core-Journals]]
* [[Notes|Core-Notes]]
* [[Scenes|Core-Scenes]]
* [[Tokens|Core-Tokens]]

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to change permissions for all entities of a valid type with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.
* [[Tokens|Core-Tokens]] <sup>Tagger</sup> (and their originating actor)

## Change For

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to have their permission changed.

## Permission

* Default
* None
* Limited
* Observer
* Owner

## Notes

* This action only triggers when a Gamemaster-level user is logged in.
* While Roll Tables, Decks, and Macros all have permissions levels, this action is currently not able to target them.

# Page Last Updated
* Foundry 12.331
* MATT 12.02