# Change Permission

Changes [[permission|https://foundryvtt.com/article/users/]] levels of the selected entity.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Actors|Core-Actors]] in the directory or within a compendium
* [[Items|Core-Items]] in the directory or within a compendium
* [[Journals|Core-Journals]] in the directory.
  * Journal pages within a journal.
* [[Scenes|Core-Scenes]] in the directory.
  * Requires [[Monk's Scene Navigation]] installed.
  * ``None`` or ``Observer`` levels only.
* [[Tokens|Core-Tokens]]
  * Targeting an unlinked token on the canvas will only change ownership of that specific token; it will not extend to the originating actor within the directory.


### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to change the permission level for the Current Action Collection.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to change permissions for all entities of a valid type with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>
  * Targeting an unlinked token on the canvas will only change ownership of that specific token; it will not extend to the originating actor within the directory.

## Change For

* Everyone
* Triggering Player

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
MATT 11.18