# Infinite Loops

Infinite loops are the result of either a circle being built in your action flow, or a tile causing an event that causes the tile to trigger itself again, causing the event again, and so on.

## $\color{Red}{\textsf{Do Not Do This!}}$

[[https://github.com/ironmonk88/monks-module-wiki/blob/74aef2bf1126fcda856c1cb6a7f514d149eae240/MATT/Infinite_Loops/Infinite_Loops_01.png]]

Above is a theoretical (by which I mean I'm not testing it) tile setup that will crash your Foundry instantly upon loading in. It makes use of the [[Landing|MATT-Landing]] and [[Jump to Landing|MATT-Jump to Landing]] actions, and is triggered on ``Scene Change``.

In order to fix this, you would have to set your Foundry to [[safe mode|https://foundryvtt.com/article/game-worlds/]] and delete the tile.

## $\color{Red}{\textsf{Also Don't Do This}}$

[[https://github.com/ironmonk88/monks-module-wiki/blob/74aef2bf1126fcda856c1cb6a7f514d149eae240/MATT/Infinite_Loops/Infinite_Loops_Zombie_Apocalypse_Example.gif]]

Example of a tile that [[creates tokens|MATT-Create Token]] within itself, which triggers on ``Token Creation`` to create another token, resulting in ~~a zombie apocalypse~~ your Foundry data going crazy.

## Causing Infinite Loops

[[Landings|MATT-Landing]] and any of the various logic functions that redirect the action flow to landings can cause an infinite loop if the landing is placed before the jump/redirect to that landing.

Other ways to cause infinite loops include doing something that will trigger the tile and cause the resulting action again (these are not all possible ways to create an infinite loop, just some examples).
* An `On Token Create` trigger that [[Creates a Token|MATT-Create Token]] within the tile.
* An `On Rotate` trigger that [[Rotates|MATT-Rotation]] a token within the tile.
* An `On Elevation Change` trigger that changes the [[Elevation|MATT-Elevation]] of a token within the tile.

## Using Infinite Loops

Several sample tiles such as the [[Clock\|ST-Clock]] or [[Lighthouse\|ST-Lighthouse]] use infinite loops; you need to make sure there's enough actions & delay involved in the loop so it isn't trying to run everything all at once. There isn't a magic number, but usually a 0.2 second delay will be enough; this can vary depending on your PC/hosting method processing power.

Having an infinite loop running while editing tiles and other canvas objects will usually cause all your changes to be lost, if the scene document gets re-written before any changes you made were saved.

Having infinite loops running can impact your Foundry performance.

## Interrupting Infinite Loops

* Deactivate the tile; either by right-clicking and doing it manually, or with another tile using the [[Activate/Deactivate|MATT Activate Deactivate]] action.
* Another tile can use [[Stop All Remaining Actions|MATT-Stop Remaining Actions]] targeting the looping tile; this may have some timing issues depending on where in the loop the stop is triggered.
* Making the loop conditional based on a [[variable|MATT-Variable]] or [[Tag|MATT-Use Tagger]].

## Page Last Updated

MATT 11.22