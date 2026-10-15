# Check Entity Count

Depending on how you use this, it can be used to do slightly different things.

* Checks to see if any previous `Filters` are met, and then continues or doesn't based on the result.
  * The various `Filter` actions require this one to be following the filter/group of filters in the action list.
* Counts the number of tokens within the tile.
* Counts the number of entities with a specific [[Use Tagger|MATT-Use Tagger]] Tag.

When running a basic filter on the triggering token, just leave this at `Current Tokens` with a value of `> 0`; or `Current Tile` if you're filtering the tile instead.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target an entity; the following entity types are able to be targeted.

* [[Drawings|Core-Drawings]]
* [[Lights|Core-Lights]]
* [[Sounds|Core-Sounds]] 
* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]
* [[Walls|Core-Walls]]

> There's no reason to ever use Select Entity on this action that I can think of. If you can target the entity with this action, it exists, there isn't much need to check. -Crow

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to check whether the triggering token exists.

Selecting this will cause $\color{Red}{\textsf{a bright red warning}}$ to appear in the window because you probably should never be using this.

> There's also next to no reason to ever use this. If a player triggered the tile, 99% of the time there's going to be a triggering token. It's main use cases are if you want certain actions to not run if the GM triggers a tile without a token selected, and even then, Current Token will work too. -Crow

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to count the number of tokens within the triggering tile, then continue based on the result.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to count the number of player tokens on the scene, then continue based on the result.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to check whether an entity exists; and whether the entity meets any filters preceding this action if applicable.

$\color{Green}{\textsf{Use this}}$ If you're using filters before this action, this is the option you want.

By default this starts on `Current Tokens`. Click the button again to have the dropdown appear to select other collections.

* Current [[Actors|Core-Actors]] Collection
* Current [[Drawings|Core-Drawings]] Collection
* Current [[Items|Core-Items]] Collection
  * The only use case for this parameter in this action is if it follows a [[Roll Table|MATT-Roll Table]] action and you want to check if it rolled an item.
* Current [[Journals|Core-Journals]] Collection
  * The only use case for this parameter in this action is if it follows a [[Roll Table|MATT-Roll Table]] action and you want to check if it rolled a journal.
* Current [[Macros|Core-Macros]] Collection
  * The only use case for this parameter in this action is if it follows a [[Roll Table|MATT-Roll Table]] action and you want to check if it rolled a macro.
* Current [[Scenes|Core-Scenes]] Collection
  * The only use case for this parameter in this action is if it follows a [[Roll Table|MATT-Roll Table]] action and you want to check if it rolled a scene.
* Current [[Tiles|Core-Tiles]] Collection
  * Use this if you're [[filtering an attribute|MATT-Filter by Attributes]] on tiles.
* Current [[Tokens|Core-Tokens]] Collection 
  * 95% of the time, ``Current Tokens`` is what you'll want to leave this on.
* Current [[Users|Core-Users]] Collection
* Current [[Walls|Core-Walls]] Collection 
  * This one can be used with [[Filter by Attributes|MATT-Filter by Attributes]] & [[door triggers|MATT-Triggering a Tile via Door]] for various effects.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to count the number of entities that exist with this Tag according to your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Drawings|Core-Drawings]] <sup>Tagger</sup>
* [[Lights|Core-Lights]] <sup>Tagger</sup>
* [[Sounds|Core-Sounds]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>
* [[Walls|Core-Walls]] <sup>Tagger</sup>


## Count

The number of `Current Entities` this action needs to look for to decide whether to continue or not.

* You need an operator.
* `< > =` are all operators that can be used to tune your tile trigger: `= 10` or `< 10`.
  * `≤ ≥` Do not work, use `>=` and `<=`: `<= 10`.
  * `!=` The inequality operator works here: `!= 10`.
* You **need** a space between your operators and the value: : `= 10`.
* `{{value.text.[0]}}` can be used with this action following a [[Roll Table|MATT-Roll Table]] action, then continues depending on the result.
* `{{value.totalPlayers}}` can be used with this action and a macro to continue depending on the player count, see [[Reference Player Count|ST-Reference Player Count]].
* `{{variable.name}}` to reference a MATT [[Variable|MATT-Variable]].

## If None Exist Go To

Optional: Enter the exact name of a [[Landing|MATT-Landing]] that will be jumped to if the desired count isn't met. If left blank, the action thread will instead stop if the count isn't met.

## Notes

* This action used to display as `Continue if` in the action list; you may still see this in older screenshots or videos.
* $\color{red}{\textsf{Warning}}$: This action can result in [[Infinite Loops|MATT-Infinite Loops]] and crash your Foundry. Use responsibly.

# Sample Tiles That Use This Action

* [[Boss Music\|ST-Boss Music]]
* [[Combat State Filter|ST-Combat-State-Filter]]
* [[Chess Piece Capture\|ST-Chess Piece Capture]]
* [[Death Save Script\|ST-Death Save Script]]
* [[Door w/ Open, Closed, and Secret Images\|ST-Door with Open, Closed, and Secret Images]]
* [[Elevation Filter\|ST-Elevation Filter]]
* [[Hidden Path\|ST-Hidden Path]]
* [[Item Filter\|ST-Item Filter]]
* [[Language Filter, D&D 5E\|ST-Language-Filter-DnD-5E]]
* [[Language Filter, PF 2E\|ST-Language-Filter-PF-2E]]
* [[Motion Activated Door\|ST‐Motion Activated Door]]
* [[Name Filter\|ST-Name Filter]]
* [[Ooze Splitter\|ST-Ooze-Splitter]]
* [[Passive Skill Filter\|ST-Passive Skill Filter]]
* [[Random Gravestone Generator\|ST-Random Gravestone Generator]]
* [[Reset Scene\|ST-Reset Scene]]
* [[Rotation Puzzle, Basic\|ST-Rotation Puzzle Basic]]
* [[Tag Filter\|ST-Tag Filter]]
* [[Token Magic FX on Hover\|ST-Token Magic FX on Hover]]
* [[Trigger Happy\|ST-Trigger Happy]]
* [[UI Button\|ST-UI Button]]

# Page Last Updated
* Foundry 13.351
* MATT 13.06