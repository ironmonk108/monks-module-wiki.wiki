# Trigger Methods

You can select multiple trigger methods on one tile; to have different sets of actions run based on what method was used to trigger the tile, see [[auto-landings|MATT-Landing#automatic-landings]].

If a tile has multiple trigger methods, any that have their requirements met will occur; this can result in double triggers. This is mainly an issue when a tile has both `enter` and `stop within tile`, or `exit` and `movement` at the same time. Pick one or the other, or use auto-landings. It can also occur with the various combat triggers, such `combat start`, `round start`, and `turn` all triggering when combat is started.

## Token Movement Based triggers

See [[Token Sizes & Tiles|MATT-Token-Sizes-and-Tiles]] for more information regarding the enter & exit triggers.

The tile's Z-index does not matter when triggering tiles; it will trigger regardless of a triggering token's elevation even when the tile is in the foreground. Use an [[Elevation Filter|ST-Elevation Filter]] to control it if token elevation is important.

$\color{Yellow}{\textsf{DnD 5E}}$: The D&D 5E system now adjusts the token's animation based on actor speed, but not the token's actual detection box. This can lead to slower than usual characters triggering a tile before they reach it visually.

### Enter

This triggers when a token enters the tile.

$\color{Yellow}{\textsf{Important}}$: This does NOT include the triggering token when used with "Tokens Within Tile" as your first action's target unless you add a small [[delay|MATT-Delay Actions]] before the first action. The token _is_ entering, the tile triggers, and it hasn't fully finished entering yet without the delay.

$\color{Yellow}{\textsf{Important}}$: This trigger doesn't work if the token's endpoint is adjacent to the edge of the scene canvas. The easiest fix is just leave scene padding on and don't put tiles near the edge of the scene.

### Exit

This triggers when a token exits the tile.

### Movement

This is triggered by a token starting their movement from within the tile.

### Stop Within Tile

This is triggered when a token stops within a tile.

## Elevation Change

This will trigger when a token within the tile changes elevation.

## Rotation

This will trigger when a token within the tile is rotated.

## Click Based Triggers

You can use single-click or double-click on a tile, but not together. Using both with [[auto-landings|MATT-Landing#automatic-landings]] will result in the double-click not triggering and just triggering the click twice. This also applies for right-click/double right-click.

None of the various click triggers can be triggered by clicking a tile beneath a token; clicking the token takes priority.

You can use [[Check Value|MATT-Check-Value]] to add in logic based on whether `alt`, `ctrl`, or `shift` was held while clicked.

### Click

The tile is triggered from a user clicking within the tile.

### Right-Click

The tile is triggered from a user right-clicking within the tile.

This includes when right-clicking when trying to pan the canvas around. 
> Don't set up a right-click trigger tile that deletes your entire combat encounter and just put it in the middle of the map like someone I know. -Crow

### Double-Click

The tile is triggered from a user double-clicking within the tile.

### Double Right-Click

The tile is triggered from a user double right-clicking within the tile.

## Token Create

The tile is triggered whenever a token is created within the tile.

$\color{Yellow}{\textsf{Important}}$: This trigger method doesn't respect the game paused settings, and can be triggered regardless of whether its allowed.

$\color{Red}{\textsf{Warning}}$: I personally recommend against having this trigger on any tile that creates tokens. See [[infinite loops|MATT-Infinite Loops]]. If your loop results in an instantaneous Foundry crash and bloats your world with token data, you may be in trouble.

## Hover In

Any mouse-over entering triggers the tile.

## Hover Out

Any mouse-over exiting triggers the tile.

## Combat Based Triggers

These all trigger when a combat *linked* to the scene they are part of is occurring.

You can use [[Filter by Distance|MATT-Filter Tokens by Distance]] to limit these to running only if the token whose turn is up is within the triggering tile.

$\color{Yellow}{\textsf{Important}}$: As of Foundry V13, combats are *unlinked* from any scene by default.

### Combat Start

Combat starting on the scene triggers the tile.

### Combat Round

This triggers the tile every time a new combat round starts.

### Combat Turn Start

This triggers the tile every time a new turn starts during a combat encounter.

### Combat Turn End

This triggers the tile every time a turn ends during a combat encounter.

### Combat End

This triggers a tile after combat is ended.

## Scene Change

Runs the tile actions when the scene is loaded by a player. If the scene is activated, it will trigger for each player loading in without any extra filtering.

$\color{Red}{\textsf{Warning}}$: I personally recommend against having this trigger on any tile that runs an [[infinite loop|MATT-Infinite Loops]]. If your loop results in an instantaneous Foundry crash, you may be in trouble.

## Manually Activate

This can be triggered in several ways. Technically it's just a trigger method with no hook event; it can still have other trigger methods as well. It's recommended to use this if you just need it to be triggered by one of the following:

* By right-clicking the tile and clicking the button that looks like a power button.
  * Deactivated tiles can be triggered via this method for testing purposes.
* Via another tile's [[Trigger Tile|MATT-Trigger Tile]] action.
* Via a [[door trigger|MATT-Triggering a Tile via Door]].
* Via a [[journal trigger|MATT-Triggering a Tile via Journal]].
* Via a [[macro trigger|MATT-Triggering a Tile via Macro]].
* Via a scene region.


## Door Trigger 

This one is specifically used with the ``Tiles Under Door`` targeting option of [[door triggers|MATT-Triggering a Tile via Door]]. It is not required if the door triggers the tile either directly or via [[Tagger|MATT-Use Tagger]].

## Lighting Change

This triggers once whenever the scene's global lighting value changes.

## Lighting Animation

This triggers whenever the scene's lighting animation changes one full percentage. This will trigger multiple times per lighting change without using logic. Logic branches can be created using [[Check Value|MATT-Check Value]] to run events for each time of day that was passed through.


## Time Change

This triggers whenever the world's time clock changes. You will likely need a separate module to adjust this, unless you're on PF2E, which has the world clock integrated.

This will trigger every second if time is auto-advancing; use [[Check Value|MATT-Check Value]] to filter it.

$\color{Yellow}{\textsf{Important}}$: D&D 5E & PF2 systems both auto-advance time six seconds after each combat turn, causing this to trigger.

# Page Last Updated
* Foundry 13.351
* MATT 13.06
* D&D 5E 5.2.4