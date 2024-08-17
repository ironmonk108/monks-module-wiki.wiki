# [[Monk's Active Tile Triggers|https://foundryvtt.com/packages/monks-active-tiles]]

Also known MATT; a module for doing things as simple as setting up simple triggers to pause the game if your players try to run around when you're not looking, or creating an interactive and immersive environment for your players.

# Installation

Install the module via Foundry's Add-on Modules screen.

# $\color{red}{\textsf{PF2 Users, 5.15.2 Warning}}$

PF2's 5.15.2 update caused MATT's [[Remove Item|MATT-Remove Item]] action to soft brick the token and actors it triggered on; in MATT 11.27, there is a macro in the module compendium called `Remove Corrupted Conditions` that has instructions on using it to restore bricked actors.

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

# Beginner Section

1. [[Frequently Asked Questions|MATT-FAQ]]
2. [[Sample Tiles|MATT-Sample Tiles]] Check here for working examples of various functions.
3. [[Tile Templates|MATT-Tile Templates]] Monk's Active Tile Triggers adds a Tile Directory for storing your favorite tiles.
4. [[Tile Configuration Window]] covers the various configuration options.
5. [[Trigger Methods|MATT-Trigger Methods]]
6. [[MATT Targeting]]
7. [[Space is Important|MATT-Space is Important]] goes over when to use or not use a space.
8. [[Token Sizes and Tiles|MATT-Token Sizes and Tiles]]
9. [[MATT Module Settings]]
10. [[Hiding Tiles|Core-Hiding Tiles]]

# Intermediate Section

1. [[Action Flow & Action Threads|Action Flow & Action Threads]] <sup>WIP -Crow</sup>
2. [[Filters & Current Action Collection|MATT-Filters & Current Action Collection|]] <sup>WIP -Crow</sup>
3. [[Triggering a Tile via Door|MATT-Triggering a Tile via Door]]
4. [[Triggering a Tile via Journal|MATT-Triggering a Tile via Journal]]
5. [[Triggering a Tile via Macro|MATT-Triggering a Tile via Macro]]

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

The action list is extremely long and can be scrolled through.

Actions added by modules are grouped by module at the bottom of the action list.

## Core Actions

* [[Activate/Deactivate|MATT-Activate/Deactivate]] <sup>GM</sup>
* [[Active Effect|MATT-Active Effect]]
* [[Add Item|MATT-Add Item]]
* [[Add to Combat|MATT-Add to Combat]]
* [[Alter|MATT-Alter]] <sup>GM</sup>
* [[Attack|MATT-Attack]]
* [[Change Permissions|MATT-Change Permissions]] <sup>GM</sup>
* [[Change Scene|MATT-Change Scene]]
* [[Change Wall/Door|MATT-Change Wall/Door]]
* [[Chat Message|MATT-Chat Message]] - this action has additional functionality with the [[Polyglot|https://foundryvtt.com/packages/polyglot]] module.
* [[Close Dialog|MATT-Close Dialog]]
* [[Create Journal Note|MATT-Create Journal Note]]
* [[Create Token|MATT-Create Token]]
* [[Delay Actions|MATT-Delay Actions]]
* [[Delete Entities|MATT-Delete Entities]]
* [[Elevation|MATT-Elevation]]
* [[Game Time|MATT-Game Time]]
* [[Global Volume|MATT-Global Volume]]
* [[Hurt/Heal|MATT-Hurt/Heal]]
* [[Move|MATT-Move]]
* [[Open a Journal|MATT-Open a Journal]]
* [[Open an Actor Sheet|MATT-Open an Actor Sheet]]
* [[Open URL|MATT-Open URL]]
* [[Pan Canvas|MATT-Pan Canvas]]
* [[Pause Game|MATT-Pause Game]]
* [[Ping|MATT-Ping]]
* [[Play Sound File|MATT-Play Sound File]]
* [[Playlist|MATT-Playlist]]
* [[Preload Scene|MATT-Preload Scene]]
* [[Preload Tile Images|MATT-Preload-Tile-Images]]
* [[Remove Item|MATT-Remove Item]]
* [[Reset Fog of War|MATT-Reset Fog of War]]
* [[Reset Tile Trigger History|MATT-Reset Tile Trigger History]]
* [[Roll Table|MATT-Roll Table]]
* [[Rotation|MATT-Rotation]]
* [[Run Code|MATT-Run Code]]
* [[Run Macro|MATT-Run Macro]]
* [[Scene Background|MATT-Scene Background]]
* [[Scene Lighting|MATT-Scene Lighting]]
* [[Scrolling Text|MATT-Scrolling Text]]
* [[Send Notification|MATT-Send Notification]]
* [[Set Active Tiles Current Collection|MATT-Set Active Tiles Current Collection]]
* [[Set Active Tiles Variable|MATT-Set Active Tiles Variable]]
* [[Show Dialog|MATT-Show Dialog]]
* [[Show Image|MATT-Show Image]]
* [[Show/Hide|MATT-Show/Hide]] <sup>GM</sup>
* [[Shuffle Collection|MATT-Shuffle Collection]]
* [[Stop Sounds|MATT-Stop Sounds]]
* [[Stop Token Movement|MATT-Stop Token Movement]]
* [[Switch Tile Image|MATT-Switch Tile Image]] <sup>GM</sup>
* [[Target|MATT-Target]]
* [[Temporary Tile Image|MATT-Temporary Tile Image]]
* [[Teleport|MATT-Teleport]]
* [[Tile Animation|MATT-Tile Animation]] <sup>GM</sup>
* [[Trigger Tile|MATT-Trigger Tile]]
* [[Write to Journal|MATT-Write to Journal]]

## Filters

* [[Check Entity Count|MATT-Check Entity Count]]
* [[Check Tile Trigger Count|MATT-Check Tile Trigger Count]]
* [[Check Value|MATT-Check Value]]
* [[Check Variable|MATT-Check Variable]]
* [[Filter by Attributes|MATT-Filter by Attributes]]
* [[Filter by Condition|MATT-Filter by Condition]]
* [[Filter by Items in Inventory|MATT-Filter by Items in Inventory]]
* [[Filter by Token Trigger Count|MATT-Filter by Token Trigger Count]]
* ~~[[Filter by Visibility|MATT-Filter by Visibility]]~~ <sup>This action has been removed until an issue with Foundry can be worked around.</sup>
* [[Filter Tokens by Distance|MATT-Filter Tokens by Distance]]
* [[Position in the List|MATT-Position in the List]]
* [[Random Number|MATT-Random Number]]

## Action Flow

* [[Check Data|MATT-Check Data]]
* [[Jump to Landing|MATT-Jump to Landing]]
* [[Landing|MATT-Landing]]
* [[Loop Through Entities|MATT Loop Through Entities]]
* [[Redirect Based on Method|MATT Redirect Based on Method]]
* [[Redirect Based on Player Type|MATT-Redirect Based on Player Type]]
* [[Run All Batch Actions|MATT-Run All Batch Actions]]
* [[Stop Additional Tiles Triggering|MATT-Stop Additional Tiles Triggering]]
* [[Stop Remaining Actions|MATT-Stop Remaining Actions]]

## Additional Module Integrations

These all require their respective module to be installed and active in order to use these functions.

### [[Forge Compendium Browser|https://foundryvtt.com/packages/forge-compendium-browser]] Additions. Only available on [[Forge|https://forge-vtt.com/]].

* [[Open Book|MATT-Open Book]]

### [[Lock & Key|https://foundryvtt.com/packages/locknkey]] Additions

* [[Filter by Lock State|MATT-Filter by Lock State]]
* [[Lock|MATT-Lock]]
* [[Loot Inventory|MATT-Loot Inventory]]
* [[Toggle Lock|MATT-Toggle Lock]]
* [[Unlock|MATT-Unlock]]

### [[Forien's Quest Log|https://foundryvtt.com/packages/forien-quest-log]] Additions

* [[Open FQL Quest|MATT-Open FQL Quest]]
* [[Open FQL Quest Log|MATT-Open FQL Quest Log]]

### ~~[[Kandashi's Fluid Canvas|https://foundryvtt.com/packages/kandashis-fluid-canvas]]~~ This module has not been updated past Foundry V9.

* ~~[[Execute Effect|MATT-Execute Effect]]~~ <sup>This link isn't being added until the module is updated.</sup>

### [[Tagger|https://foundryvtt.com/packages/tagger]] Additions

* [[Alter Tag|MATT-Alter Tag]]

### [[Party Inventory|https://foundryvtt.com/packages/party-inventory]] Additions

* [[Open Party Inventory|MATT-Open Party Inventory]]

### [[DFreds Convenient Effects|https://foundryvtt.com/packages/dfreds-convenient-effects]] Additions

* [[Convenient Effect|MATT-Convenient Effect]]
* [[Filter by Convenient Effect|MATT-Filter by Convenient Effect]]

### ~~[[Confetti|https://foundryvtt.com/packages/confetti]] Additions~~ Confetti is no longer being maintained; use Celebrate's action below instead.

* ~~[[Shoot Confetti|MATT-Confetti's Shoot Confetti]]~~ 

### [[Celebrate|https://foundryvtt.com/packages/celebrate]] Additions

* [[Shoot Confetti|MATT-Celebrate's Shoot Confetti]]

### [[FX Master|https://foundryvtt.com/packages/fxmaster]] Additions

* [[Clear All Effects|MATT-Clear All Effects]]
* [[Weather Effects|MATT-Weather Effects]]

### [[Monk's Chat Timer|https://foundryvtt.com/packages/monks-chat-timer]] Additions

* [[Chat Timer|MATT-Chat Timer]]

### [[Monk's Combat Details|https://foundryvtt.com/packages/monks-combat-details]] Additions

* [[Add Combat Placeholder|MATT-Add Combat Placeholder]]

### [[Monk's Enhanced Journal|https://foundryvtt.com/packages/monks-enhanced-journal]] Additions

* [[Change Quest Status|MATT-Change Quest Status]]
* [[Select Monsters From Encounter|MATT-Select Monsters From Encounter]]
* [[Start Encounter|MATT-Start Encounter]]

### [[Monk's Sound Enhancements|https://foundryvtt.com/packages/monks-sound-enhancements]] Additions

* [[Play Actor Sound|MATT-Play Actor Sound]]

### [[Monk's Tokenbar|https://foundryvtt.com/packages/monks-tokenbar]] Additions

* [[Assign XP|MATT-Assign XP]]
* [[Change Movement Mode|MATT-Change Movement Mode]]
* [[Redirect Request Results|MATT-Redirect Request Results]]
* [[Request Contested Roll|MATT-Request Contested Roll]]
* [[Request Roll|MATT-Request Roll]]

### [[Perceptive|https://foundryvtt.com/packages/perceptive]] Additions

* [[Filter Objects Spotted By|MATT-Filter Objects Spotted By]]
* [[Filter Tokens Having Spotted|MATT-Filter Tokens Having Spotted]]
* [[Spot Object|MATT-Spot Object]]

### [[Rideable|https://foundryvtt.com/packages/rideable]] Additions

* [[Filter Ridden|MATT-Filter Ridden]]
* [[Filter Riders|MATT-Filter Riders]]
* [[Filter Riders of Mount|MATT-Filter Riders of Mount]]
* [[Mount|MATT-Mount]]
* [[Mount to This Tile|MATT-Mount to This Tile]]
* [[Toggle Mount|MATT-Toggle Mount]]
* [[Unmount|MATT-Unmount]]
* [[Unmount Riders|MATT-Unmount Riders]]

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