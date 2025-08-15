[[https://github.com/ironmonk88/monks-module-wiki/blob/2d151c0edb4339db2b787547783733e4860bb702/MATT/Actions/Open_an_Actor_Sheet/Open_an_Actor_Sheet_Example.gif]]

# Open an Actor Sheet

Opens the actor sheet of the targeted tokens or actors.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly open the actor sheet of an actor or token.

* [[Actors|Core-Actors]] in the directory or within a compendium.
* [[Tokens|Core-Tokens]]

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Opens the sheets of all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Open's each player's assigned character sheet for that player. Does nothing for the Gamemaster.

### Current Actor Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

By adding this action following a [[Roll Table|MATT-Roll Table]] action, if the table's results are actors, they will be opened.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Opens the actor sheets of all tokens with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Show To

Who has the actor sheet opened for them.

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to have them open the actor sheet.

## Notes
* The sheets being opened are subject to Foundry's permission levels.
  * ``None`` Can't open the sheet.
  * ``Limited`` Opens the sheet's background.
  * ``Observer`` Opens the full sheet. Unable to edit.
  * ``Owner`` Full permissions for the sheet.
* $\color{yellow}{\textsf{PF2E Users}}$: The Party sheet is **not** open-able with this action.

# Page Last Updated
* Foundry 13.347
* MATT 13.04
* PF2E 7.3.1