# [[Monk's Active Tile Triggers|https://foundryvtt.com/packages/monks-active-tiles]]

Also known MATT; a module for doing things as simple as setting up simple triggers to pause the game if your players try to run around when you're not looking, or creating an interactive and immersive environment for your players.

# Installation

Install the module via Foundry's Add-on Modules screen.


# $\color{yellow}{\textsf{Missing New Action Button}}$

There is currently a rare bug where some users have reported the `New Action` & `Edit Action` buttons to be missing; you can now click the entire header to add a new action for the time being.

This bug is caused by having the font size set to 6+; lower it to 5 to make them reappear.

# $\color{red}{\textsf{MIDI Users}}$

MATT's [[Attack|MATT-Attack]] action currently does not work with MIDI's combat workflow modifications; any Attacks ran will not auto-roll damage, and possibly other issues. There is no ETA. Please log any issues that occur with using them both [[here|https://github.com/ironmonk88/monks-active-tiles/issues/new/choose]].

# $\color{yellow}{\textsf{Upcoming Breaking Changes}}$

* [[Hurt/Heal|MATT-Hurt/Heal]] will be updated at some point and no longer work if there is a space between the operator and the value. Please delete the space in any actions you may have with it.

# MATT is Not a Replacement for a GM

You're going to need a Gamemaster logged in to utilize some of MATT's functionality. There is no way around this due to the way Foundry handles permissions. In general, if its something a player cannot do on their own, it's going to require a GM as MATT just routes things players lack permission for through the GM.

<sup>GM</sup> next to an action means it requires a Gamemaster level user to be logged in on Foundry. Some other actions may require a GM for secondary options; please double-check an action's notes if you have issues (these may not be 100% up to date in this area, and can depend on your player settings as well). 

# $\color{Yellow}{\textsf{Don't Put Scenes In Compendiums Without Either Tagger or Adventure Packing}}$

Just like links everywhere else in Foundry, tile actions **will** break when cloned/copied because the IDs are not the same as the original. Either [[Use Tagger|MATT-Use Tagger]] for the actions that Tagger works with and fix the ones that don't, or use core Foundry's [[Adventure Document|https://foundryvtt.com/article/adventure/]]'s ability to maintain IDs.

# Miscellaneous MATT Notes

* Actions with text fields, such as Chat Message & Notification continue to store their text data when swapped into another action. While not a big deal, this could still add up in your data. I recommend just deleting these actions if you decide you need to replace them with a different one.
* You can duplicate actions in the list by right-clicking on them.
* When setting up complex tiles involving landings & redirects, it is recommended to add "feedback" actions; IE, a chat message to show where the thread went. This makes it much easier to diagnose problems. You'll see these in some of the [[Sample Tiles|MATT-Sample Tiles]].
* There is no limit on the number of actions per tile; though the more you add, the more data it adds to your tile and scene. Our currently known record is 600 separate actions on one tile.
* You can drag & drop an action from one tile to another tile.
* You can insert actions above or below another action by right-clicking.
* Adds the `Trigger Tile` behavior to core regions.
  * $\color{green}{\textsf{New}}$ 12.02 Now passes data such as trigger method to the tile.
* $\color{green}{\textsf{New}}$ 12.02 Tile caching; instead of having to search through all tiles every time a trigger is requested, the tiles are already cached and the trigger knows exactly which tiles would apply.
* $\color{red}{\textsf{PF2 Users, 5.15.2 Warning}}$ PF2's 5.15.2 update caused MATT's [[Remove Item|MATT-Remove Item]] action to soft brick the token and actors it triggered on; in MATT 11.27, there is a macro in the module compendium called `Remove Corrupted Conditions` that has instructions on using it to restore bricked actors.


# Beginner Section

1. [[Frequently Asked Questions|MATT-FAQ]]
2. [[Sample Tiles|MATT-Sample Tiles]] Check here for working examples of various functions.
3. [[Tile Templates|MATT-Tile Templates]] Monk's Active Tile Triggers adds a Tile Directory for storing your favorite tiles.
4. [[Tile Configuration Window]] covers the various configuration options.
5. [[Trigger Methods|MATT-Trigger Methods]]
6. [[Actions|MATT-Actions]] covers the different behaviors and logic that can be ran when triggered.
7. [[MATT Targeting]]
8. [[Space is Important|MATT-Space is Important]] goes over when to use or not use a space.
9. [[Token Sizes and Tiles|MATT-Token Sizes and Tiles]]
10. [[MATT Module Settings]]
11. [[Hiding Tiles|Core-Hiding Tiles]]

# Intermediate Section

1. [[Action Flow & Action Threads|Action Flow & Action Threads]] <sup>WIP -Crow</sup>
2. [[Filters & Current Action Collection|MATT-Filters & Current Action Collection|]] <sup>WIP -Crow</sup>
3. [[Triggering a Tile via Door|MATT-Triggering a Tile via Door]]
4. [[Triggering a Tile via Journal|MATT-Triggering a Tile via Journal]]
5. [[Triggering a Tile via Macro|MATT-Triggering a Tile via Macro]]
6. [[Triggering a Tile via Region|MATT-Triggering a Tile via Region]] <sup>WIP -Crow</sup>

# Advanced Section

1. [[Infinite Loops|MATT-Infinite Loops]]
2. [[Batching|MATT-Batching]]
3. [[MATT Macro Arguments|MATT-Macro Arguments]]
4. [[Handlebar Expressions|MATT-Handlebar Expressions]]
6. [[MATT Variables|MATT-Variable]]

# [[Tagger|https://foundryvtt.com/packages/tagger]]

This module deserves it's own section here; it allows for actions to target multiple entities at once without having to duplicate and manually target each one.

* Having it installed adds the [[Use Tagger|MATT-Use Tagger]] targeting option to most actions.
* In a tile's action list, a directly targeted entity's ID will be replaced with the first Tag on that entity to make identification easier.
* Using Tags will allow action targets to still work after copying a scene or moving it between worlds. Any actions that don't accept Tags, unfortunately, will still need to be manually fixed unless you use [[Scene Packer|https://foundryvtt.com/packages/scene-packer]].
* When used in conjunction with [[Token Attacher|https://foundryvtt.com/packages/token-attacher/]], it allows for prefabs to be made of multi-entity objects, such as a building complete with lights, sounds, and working trigger-able tiles. See Baileywiki's video [[here|https://www.youtube.com/watch?v=b3wh5n_kMrI]].

# Other Modules

These modules don't directly add additional functions to MATT, but they can still be useful for various reasons.

* [[Find the Culprit|https://foundryvtt.com/packages/find-the-culprit/]] This doesn't interact with MATT in any way, but its still probably the most useful module in Foundry for troubleshooting.
* [[Token Attacher|https://foundryvtt.com/packages/token-attacher/]] allows you to attach anything on the canvas to a single token, save that token to an actor, and then you can drag & drop that token onto the scene with new copies of all the attached objects. Check out Baileywiki's video [[here|https://www.youtube.com/watch?v=b3wh5n_kMrI]].

# Action List

Actions have been moved to [[Actions|MATT-Actions]]. This link is available in the Beginner Section above as well as the sidebar, and this section here will eventually be removed.

# Bug Reporting

Please feel free to contact me on Discord if you have any questions or concerns. ironmonk88#4075

If submitting a ticket, the proper place to log it will depend on what the issue is.
* Core actions, functions, and UI: please do so on MATT's GitHub [[here|https://github.com/ironmonk88/monks-active-tiles/issues]].
* Integrated modules issues: varies depending on the module.
  * If the issue is with an action provided by one of Monk's modules, that should be logged on that module's GitHub.
  * If the issue is with an action provided by one of Saibot's modules, that should be logged on that module's GitHub.
  * If the issue is with an action provided by any other module, that should be logged on MATT's GitHub [[here|https://github.com/ironmonk88/monks-active-tiles/issues]].

# License
This Foundry VTT module, written by Ironmonk, is licensed under [GNU GPLv3.0](https://www.gnu.org/licenses/gpl-3.0.en.html), supplemented by [Commons Clause](https://commonsclause.com/).

This work is licensed under Foundry Virtual Tabletop [EULA - Limited License Agreement for module development v 0.1.6](http://foundryvtt.com/pages/license.html).

# Page Last Updated

* Foundry 13.347
* MATT 13.05