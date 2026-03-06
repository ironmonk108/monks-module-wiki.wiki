# MATT Module Settings

## Show Imageless Tile

As of Foundry V12, tiles with no image are no longer visible while on any non-tile layer; enable this setting to keep them visible regardless.

## Default Trigger

Select a type of trigger to be used as a default on newly created tiles. See [[Trigger Methods|MATT-Trigger Methods]] for descriptions.

## Default Restricted

Default [[Restricted To|Tile-Configuration-Window#restricted-tokens]] for newly created tiles.

## Default Controlled

Default [[Controlled By|Tile-Configuration-Window#controlled-by]] for newly created tiles.

## Use Core Macro Execute
Checking this box uses foundry core system to execute a macro. With this box unchecked the Macros are Handled by Active tiles primarily.

> You'll usually want to leave this off. -Crow

## Allow Players

This setting allows for players to trigger active tiles when the GM isn't present. Most useful for landing pages and journals. Some Modules will keep changelogs on your behalf if a player logs in and changes something.

Some actions still require a Gamemaster user to be logged in, even with this setting active; this is a Foundry limitation unfortunately; see [[here|Monk's-Active-Tile-Triggers#matt-is-not-a-replacement-for-a-gm]].

## Drop Items on Canvas

Allows for items to be dragged onto the canvas; this will create an interactive tile that [[adds the item|MATT-Add Item]] to the triggering token's inventory.

## Drop Item Size

Size of the tile created when dropping an item on the canvas; the size is relative to your scene's grid size.

## Drop Scene on Canvas

Allows for scenes to be dragged onto the canvas; this will create an interactive tile that [[changes the scene|MATT-Change Scene]] to that scene.

## Drop Macro on Canvas

Allows for scenes to be dragged onto the canvas; this will create an interactive tile that [[Runs That Macro|MATT-Run Macro]].

## Door Triggers 

Allows for state changes of [[doors|MATT-Triggering a Tile via Door]] to trigger a tile.

## Show Hints

Auto-suggests certain fields in some actions like [[Alter|MATT-Alter]] (attribute paths) or [[Landings|MATT-Landings]] (auto-landing names).

> The attribute lists are extremely out of date and will likely be incorrect in Foundry V10 or newer. Don't bother using them.

Instructions for finding entity attributes can found on the individual pages in [[Core|Core-Foundry]].

## Show Teleport Wash

Adds a wash screen for when a token is teleporting from one area to another. You can adjust the color of the screen. Useful if a player has photo-sensitivity to a certain color. Type in ``transparent`` to have it invisible.

## Prevent When Paused

Prevent players from triggering tiles when the game is paused.

## Allow Door Click-Through

Allows Tiles underneath a door to still be triggered if the door is clicked on.

## Show Landing Highlight

[[https://github.com/ironmonk88/monks-module-wiki/blob/d6f016986154e88ff6bcc473d1925c332f15455c/MATT/Show_Landing_Highlight/Show_Landing_Highlight.png]]

Colors [[landings|MATT-Landing]] and actions within them to help display the action thread that will occur as part of that landing. This option has eight colors, your ninth or higher landings will all be gray.

# Page Last Updated

MATT 11.12