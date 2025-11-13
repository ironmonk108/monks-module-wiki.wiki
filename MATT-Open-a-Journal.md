[[https://github.com/ironmonk88/monks-module-wiki/blob/7f782722217b95f114ecdadf74df1b488bab6b6e/MATT/Actions/Open_a_Journal/Open_a_Journal_Example.gif]]

# Open a Journal

Opens a journal for the selected players.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly select a journal to be opened.

* [[Journals|Core-Journals]] in the directory or within a compendium.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

* This will open the oldest (no way to check this, sorry) journal that each player has ownership of.
* It does nothing for the GM (they own everything).


### Current Journal Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

By adding this action following a [[Roll Table|MATT-Roll Table]] action, if the table's results are journals, they will be opened.

[[https://github.com/ironmonk88/monks-module-wiki/blob/2770fb1e42122134ef3be7eaa1aff2b360d563ce/MATT/Actions/Open_a_Journal/Open_Current_Journal_from_Rolltable.png]]

## Page

If the journal is one with multiple pages, the dropdown will be populated with the page names. Only works with journals directly targeted with ``Select Entity``. This field will not display if targeting a single page journal provided by [[Monk's Enhanced Journal]].

### Subsection

You can enter the name of a heading here to have the journal open there. This field will not display if targeting a single page journal provided by [[Monk's Enhanced Journal]].

## Show To

Who has the journal opened.

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to have them open the journal.

## As Image

If the journal is just an image, it attempts to show it as just an image window instead of a journal.

## Permissions

How you want to handle permission level regarding the journal being opened.



* Check Permission: checks whether the selected users have permission to view the sheet, and limits the action to only those with with permission.
* Ignore Permissions: opens the journal for the users regardless of permission level.
  * This action overrides permissions on the selected journal; this currently does not apply to any pages in the journal when selecting a multi-page journal.
* Assign Limited Permission
* Assign Observer Permission
* Assign Owner Permission

[[https://foundryvtt.com/article/users/]] More information on permission levels here.

## Use Monk's Enhanced Journal

If the journal is of a type added by [[Monk's Enhanced Journal]], check this box or it will open it in the default journal UI, which will cause viewing problems.

## Notes

* There is no way to Close Journal windows.

# Page Last Updated
* Foundry 12.330
* MATT 12.02