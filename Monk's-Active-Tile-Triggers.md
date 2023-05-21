# [[Monk's Active Tile Triggers|https://foundryvtt.com/packages/monks-active-tiles]]

Also known MATT; a module for doing things as simple as setting up simple triggers to pause the game if your players try to run around when you're not looking, or creating an interactive and immersive environment for your players.

# Installation

Install the module via Foundry's Add-on Modules screen.

# [[https://github.com/ironmonk88/monks-module-wiki/blob/a396e92614b2b89f9652c4be58e04f9a370063b8/Misc/Upcoming_Breaking_Changes.png]]

* [[Hurt/Heal|MATT-Hurt/Heal]] will be updated at some point and no longer work if there is a space between the operator and the value. Please delete the space in any actions you may have with it.

# For Former Users of Crow's Guide

* Well, this has gone from a Google document titled "How to Abuse MATT" to the unofficial wiki, and now to the official wiki for MATT. Its been quite a journey.
* I am not updating every action with a screenshot of the action window anymore; that was too much work keeping that updated.
* Any macros meant to by run by tiles are now included in the [[Sample Tile|MATT-Sample Tiles]] itself. 
* I am currently not going to be maintaining a list of attributes for each entity type; the links to each entity type now include instructions on finding the attributes in the console. I may revisit this if I can find a way to automate it in the future.

# Miscellaneous MATT Notes

* <sup>GM</sup> next to an action means it requires a Gamemaster level user to be logged in on Foundry.
* Actions with text fields, such as Chat Message & Notification continue to store their text data when swapped into another action. While not a big deal, this could still add up in your data. I recommend just deleting these actions if you decide you need to replace them with a different one.
* You can duplicate actions in the list by right clicking on them.
* When setting up complex tiles involving landings & redirects, it is recommended to add "feedback" actions; IE, a chat message to show where the thread went. This makes it much easier to diagnose problems. You'll see these in some of the [[Sample Tiles|MATT-Sample Tiles]].
* There is no limit on the number of actions per tile; though the more you add, the more data it adds to your tile and scene. Our currently known record is 600 separate actions on one tile.
* You can now drag & drop an action from one tile to another tile.

# Starting Area

Currently in no particular order.

1. [[Frequently Asked Questions|MATT-FAQ]]
2. [[Sample Tiles|MATT-Sample Tiles]] Check here for working examples of various functions.
3. [[Tile Templates|MATT-Tile Templates]] Monk's Active Tile Triggers now adds a Tile Directory for storing your favorite tiles.
4. [[Tile Configuration Window]]
5. [[MATT Targeting]]
6. [[Space is Important|MATT-Space is Important]]
7. [[Token Sizes and Tiles|MATT-Token Sizes and Tiles]]
8. [[Triggering a Tile via Door|MATT-Triggering a Tile via Door]]
9. [[Triggering a Tile via Journal|MATT-Triggering a Tile via Journal]]
10. [[Triggering a Tile via Macro|MATT-Triggering a Tile via Macro]]
11. [[MATT Module Settings]]
12. [[Trigger Methods|MATT-Trigger Methods]]
13. [[Infinite Loops|MATT-Infinite Loops]]
14. [[Batching|MATT-Batching]]
15. [[Hiding Tiles|Core-Hiding Tiles]]
16. [[MATT Macro Arguments|MATT-Macro Arguments]]
17. [[Handlebar Expressions|MATT-Handlebar Expressions]]

# [[Tagger|https://foundryvtt.com/packages/tagger]]

This module deserves it's own section here; it allows for actions to target multiple entities at once without having to duplicate and manually target each one.

* Having it installed adds the [[Use Tagger|MATT-Use Tagger]] targeting option to most actions.
* In a tile's action list, a directly targeted entity's ID will be replaced with the first Tag on that entity to make identification easier.
* Using Tags will allow action targets to still work after copying a scene or moving it between worlds. Any actions that don't accept Tags, unfortunately, will still need to be manually fixed unless you use [[Scene Packer|https://foundryvtt.com/packages/scene-packer]].
* When used in conjunction with [[Token Attacher|https://foundryvtt.com/packages/token-attacher/]], it allows for prefabs to made of multi-entity objects, such as a building complete with lights, sounds, and working trigger-able tiles. See Baileywiki's video [[here|https://www.youtube.com/watch?v=b3wh5n_kMrI]].

# Other Modules

These modules don't directly add additional functions to MATT, but they can still be useful for various reasons.

* [[Advanced Macros|https://foundryvtt.com/packages/advanced-macros]] May or may not be required for some macros run by some [[Sample Tiles|MATT-Sample Tiles]].
* [[Director|https://foundryvtt.com/packages/director]] adds a dashboard for quickly adding or removing Tags, showing or hiding tiles, triggering tiles based on various hooks, and adds a UI for creating [[Sequencer|https://foundryvtt.com/packages/sequencer]] macros.
* [[Find the Culprit|https://foundryvtt.com/packages/find-the-culprit/]] This doesn't interact with MATT in any way, but its still probably the most useful module in Foundry for troubleshooting.
* [[Pushable Tokens|https://foundryvtt.com/packages/pushable]] This module allows your players to push or pull tokens onto MATT tiles to create puzzles.
* [[Token Attacher|https://foundryvtt.com/packages/token-attacher/]] allows you to attach anything on the canvas to a single token, save that token to an actor, and then you can drag & drop that token onto the scene with new copies of all the attached objects. Check out Baileywiki's video [[here|https://www.youtube.com/watch?v=b3wh5n_kMrI]].

# Action List

The action list is extremely long and can be scrolled through.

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
* [[Create Journal Note|MATT-Create Journal Note]]
* [[Create Token|MATT-Create Token]]
* [[Delay Actions|MATT-Delay Actions]]
* [[Delete Entities|MATT-Delete Entities]]
* [[Elevation|MATT-Elevation]]
* [[Global Volume|MATT-Global Volume]]
* [[Hurt/Heal|MATT-Hurt/Heal]]
* [[Move|MATT-Move]]
* [[Open a Journal|MATT-Open a Journal]]
* [[Open an Actor Sheet|MATT-Open an Actor Sheet]]
* [[Pan Canvas|MATT-Pan Canvas]]
* [[Pause Game|MATT-Pause Game]]
* [[Play Sound File|MATT-Play Sound File]]
* [[Playlist|MATT-Playlist]]
* [[Preload Scene|MATT-Preload Scene]]
* [[Remove Item|MATT-Remove Item]]
* [[Reset Fog of War|MATT-Reset Fog of War]]
* [[Reset Tile Trigger History|MATT-Reset Tile Trigger History]]
* [[Roll Table|MATT-Roll Table]]
* [[Rotation|MATT-Rotation]]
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
* [[Stop Token Movement|MATT-Stop Token Movement]]
* [[Stop Sounds|MATT-Stop Sounds]]
* [[Switch Tile Image|MATT-Switch Tile Image]] <sup>GM</sup>
* [[Target|MATT-Target]]
* [[Teleport|MATT-Teleport]]
* [[Tile Animation|MATT-Tile Animation]] <sup>GM</sup>
* [[Trigger Tile|MATT-Trigger Tile]]
* [[Write to Journal|MATT-Write to Journal]]

## Filters

* [[Check Entity Count|MATT-Check Entity Count]]
* [[Check Tile Trigger Count|MATT-Check Tile Trigger Count]]
* [[Filter by Attributes|MATT-Filter by Attributes]]
* [[Filter by Condition|MATT-Filter by Condition]]
* [[Filter by Items in Inventory|MATT-Filter by Items in Inventory]]
* [[Filter by Token Trigger Count|MATT-Filter by Token Trigger Count]]
* ~~[[Filter by Visibility|MATT-Filter by Visibility]]~~ <sup>This action has been removed until an issue with Foundry can worked around.</sup>
* [[Filter Tokens by Distance|MATT-Filter Tokens by Distance]]
* [[Position in the List|MATT-Position in the List]]
* [[Random Number|MATT-Random Number]]

## Action Flow

* [[Jump to Landing|MATT-Jump to Landing]]
* [[Landing|MATT-Landing]]
* [[Loop Through Entities|MATT Loop Through Entities]]
* [[Redirect Based on Player Type|MATT-Redirect Based on Player Type]]
* [[Run All Batch Actions|MATT-Run All Batch Actions]]
* [[Stop Remaining Actions|MATT-Stop Remaining Actions]]

## Additional Module Integrations

These all require their respective module to be installed and active in order to use these functions.

### [[Forge Compendium Browser|https://foundryvtt.com/packages/forge-compendium-browser]] Additions. Only available on [[Forge|https://forge-vtt.com/]].

* [[Open Book|MATT-Open Book]]

### [[Forien's Quest Log|https://foundryvtt.com/packages/forien-quest-log]] Additions

* [[Open FQL Quest|MATT-Open FQL Quest]]
* [[Open FQL Quest Log|MATT-Open FQL Quest Log]]

### ~~[[Kandashi's Fluid Canvas|https://foundryvtt.com/packages/kandashis-fluid-canvas]]~~ This module has not been updated for Foundry V10.

* ~~[[Execute Effect|MATT-Execute Effect]]~~ <sup>This link isn't being added until the module is updated.</sup>

### [[Tagger|https://foundryvtt.com/packages/tagger]] Additions

* [[Alter Tag|MATT-Alter Tag]]

### [[Party Inventory|https://foundryvtt.com/packages/party-inventory]] Additions

* [[Open Party Inventory|MATT-Open Party Inventory]]

### [[DFreds Convenient Effects|https://foundryvtt.com/packages/dfreds-convenient-effects]] Additions

* [[Convenient Effect|MATT-Convenient Effect]]
* [[Filter by Convenient Effect|MATT-Filter by Convenient Effect]]

### [[Confetti|https://foundryvtt.com/packages/confetti]] Additions

* [[Shoot Confetti|MATT-Shoot Confetti]]

### [[FX Master|https://foundryvtt.com/packages/fxmaster]] Additions

* [[Clear All Effects|MATT-Clear All Effects]]
* [[Weather Effects|MATT-Weather Effects]]

### [[Monk's Chat Timer|https://foundryvtt.com/packages/monks-chat-timer]] Additions

* [[Chat Timer|MATT-Chat Timer]]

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

# Bug Reporting

Please feel free to contact me on Discord if you have any questions or concerns. ironmonk88#4075

If submitting a ticket, please do so on this module's GitHub [[here|https://github.com/ironmonk88/monks-active-tiles/issues]].
# Support


## Contact

This wiki is being maintained by Crowguard#7458. If you have questions, find a broken link or out-dated information, just message me and I'll fix it. 

Or come over to Ironmonk's Discord channel. https://discord.gg/6rgV5HNs4v

## Monk's Modules

If you like Monk's mods and feel like being generous, stop by Monk's <a href="https://www.patreon.com/ironmonk">Patreon</a>.

Or [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/R6R7BH5MT)

Not necessary but definitely appreciated.

## Crow's Wiki

If you find the wiki helpful and feel like being generous, stop by Crow's Ko-Fi.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/crowguard)

Also not necessary but greatly appreciated.

# License
This Foundry VTT module, written by Ironmonk, is licensed under [GNU GPLv3.0](https://www.gnu.org/licenses/gpl-3.0.en.html), supplemented by [Commons Clause](https://commonsclause.com/).

This work is licensed under Foundry Virtual Tabletop [EULA - Limited License Agreement for module development v 0.1.6](http://foundryvtt.com/pages/license.html).