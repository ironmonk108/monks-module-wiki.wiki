# Change Scene

This action is used to move users between scenes.

## Scene

### Select Scene

[[https://github.com/ironmonk88/monks-module-wiki/blob/49d77f237239ba70a95c4126c3c8050acf21c0d8/MATT/MATT_Targeting/Select_Entity.png]]

Use this to directly select a scene.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/49d77f237239ba70a95c4126c3c8050acf21c0d8/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to change the scene to the one the triggering token is on.

### Active Scene

[[https://github.com/ironmonk88/monks-module-wiki/blob/b9a53dccc17cc402cfa7409adba456adacbec9a8/MATT/MATT_Targeting/Active_Scene.png]]

Use this to change the scene to the currently activated scene.

### Current Scene Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use Current Scene Collection with this action following a [[Roll Table|MaTT-Roll Table]] action to use the result if its a scene.

[[https://github.com/ironmonk88/monks-module-wiki/blob/3c73acbb85d20dbb3dc38e6f7ca8aa2e0aa6258e/MATT/Actions/Change_Scene/Change_Scenes_from_Roll_Table.png]]

### Triggering Token Scene

Changes to the scene the token that triggered this action is on.

## Activate

If this is not checked, it will only change the scene for the triggering player. If it is checked, the scene will be activated and all users will be moved to that scene.

If the target scene is already active, this action will do nothing with this checked.

## For

If the scene is not being activated, you can select which users will be pulled to the target scene.

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to have them change scenes.

## Notes

* Activating a scene requires a Gamemaster level user logged in.
* Changing to a scene the users do not have permission to access requires a Gamemaster level user logged in.
* If the module setting `Drop Scene on Canvas` is enabled, you can drag a scene from the directory onto the canvas to create a tile that changes to that scene when clicked; it will be created with its image being the scene preview.

# Page Last Updated
MATT 11.12