# Landing

This is used in conjunction with other actions for various results, or on its own for several functions.

* You can use this action on it's own as a simple label for different sections of the action thread.
* The various `Checks` can specify a landing to go to if their desired count isn't met.
* [[Jump to Landing|MATT-Jump to Landing]] can be used to jump to different sections of the action thread, or to create [[infinite loops|MATT-Infinite Loops]].
* [[Redirect Request Results|MATT-Redirect Request Results]] redirects tokens to different action threads based on the results of a [[requested roll|MATT-Request Roll]].
* Lastly, these can be used as ``Auto-Landings`` to have the tile action sequence start at a particular spot based on certain parameters. See ``Automatic Landings`` below.

The following actions require landings to be set up.

* [[Jump to Landing|MATT-Jump to Landing]]
* [[Loop Through Entities|MATT-Loop-Through-Entities]]
* [[Redirect Based on Method|MATT-Redirect Based on Method]]
* [[Redirect Based on Player Type|MATT-Redirect Based on Player Type]]
* [[Redirect Request Results|MATT-Redirect Request Results]]
* [[Show Dialog|MATT-Show Dialog]]

The following actions optionally require landings to be set up.

* [[Check Entity Count|MATT-Check Entity Count]]
* [[Check Tile Trigger Count|MATT-Check Tile Trigger Count]]
* [[Check Value|MATT-Check Value]]
* [[Check Variable|MATT-Check Variable]]
* [[Random Number|MATT-Random Number]]
* [[Trigger Tile|MATT-Trigger Tile]]

### Placing Landings

Landings are inserted in the action list above the actions intended to be run as part of that action thread.

[[https://github.com/ironmonk88/monks-module-wiki/blob/8c01dafe07e030cab2e75897929e63dc23458c88/MATT/Logic/Landing/Landing_Example_01.png]]

## Name

Capitalization, spaces, symbols; all need to match any other actions referencing this landing.

* ``landing1`` is not the same as ``Landing 1``.

### Automatic Landings

By naming a landing with an underscore ``_`` and certain parameters, when the tile is triggered, it will automatically go to the first automatic landing it finds that is valid and start the action thread there.

For example, having ``_enter`` unchecked at the start of the tile with only an ``On enter`` trigger, with a ``_player`` landing, a player triggering the tile via enter will always start at the ``_enter`` landing in the action list and never at the ``_player`` landing (unless the tile has other trigger methods besides `enter`).

[[https://github.com/ironmonk88/monks-module-wiki/blob/8c01dafe07e030cab2e75897929e63dc23458c88/MATT/Logic/Landing/Automatic_Landing_Example_01.png]]

#### Trigger Method Landings

When used on a tile with their corresponding [[triggers|MATT-Trigger Methods]], these can be used to have different sets of actions for different trigger methods.

* ``_enter``
* ``_exit``
* ``_movement``
* ``_stop`` (stop within tile)
* ``_elevation#`` Optionally appending this with a number will make it so that the action thread starts here when a token is changed to that specific elevation.
* ``_rotation``
* ``_click`` $\color{yellow}{\textsf{Important}}$: Mutually exclusive with `_dblclick`.
* ``_rightclick`` $\color{yellow}{\textsf{Important}}$: Mutually exclusive with `_dblrightclick`.
* ``_dblclick`` $\color{yellow}{\textsf{Important}}$: Mutually exclusive with `_click`.
* ``_dblrightclick`` $\color{yellow}{\textsf{Important}}$: Mutually exclusive with `_rightclick`.
* ``_create``
* ``_hoverin``
* ``_hoverout``
* ``_combatstart``
* ``_round``
* ``_turn``
* ``_turnend``
* ``_combatend``
* ``_ready``(on scene load)
* ``_manual``
* ``_door`` Only including this one for comprehensiveness; there really isn't any valid reason to use this one that I can think of; use the specific Door Trigger landings below.
* ``_darkness#`` Optionally accepts a number in the range of 0-100. It will trigger when the scene's global darkness level hits that percentage exactly. Keep in mind that core Foundry's darkness slider only accepts 5% increments.
* ``_time#`` Optionally accepts numbers; this is the number of minutes after midnight it will trigger at.

#### Direction Based Landings

The direction the token moving within the tile from will be tracked & will automatically start at the appropriate auto-landing. 

These can also be used with click triggers to have different actions depending on where they click inside the tile.
It will use whichever auto-landing it finds first in the list (the four combination directions work together; `up/down` and `left/right` are mutually exclusive).

* ``_up-left``
* ``_up-right``
* ``_down-left``
* ``_down-right``
* ``_up``
* ``_down``
* ``_left``
* ``_right``

#### User Based Landings

These are either based on the user's permission level, or their user-name.

* ``_gm`` Any GM level user triggering it will start here.
* ``_player`` Any player level user triggering it will start here.
* ``_Joe Smith`` Naming an landing ``_Joe Smith`` will automatically run the code from that point when the user Joe Smith activates the Tile.

#### [[Door Trigger|MATT-Triggering a Tile via Door]] Landings

[[https://github.com/ironmonk88/monks-module-wiki/blob/a0420e65f45d6938235ae48542f9b5499dd7b4a6/MATT/Logic/Landing/Automatic_Landings_Example_Door_Triggers.png]]

These are used with Door triggers for different actions based on how the door was interacted with.

* ``_dooropen`` Whenever the door state is changed to opened, run the code from this point.
* ``_doorclose`` Whenever the door state is changed to closed, run the code from this point.
* ``_doorlock`` Whenever the door state is changed to a locked state, run the code from this point.
* ``_doorsecret`` Whenever the door state is changed to or from secret, run the code from this point.
* ``_doorchecklock`` Whenever the locked door has an attempt to open it, run the code from this point.
  * Always place this in the action list after `_doorlock`, or it will go to this one first.
* ``_doorunlock`` Whenever the door state is changed to an unlocked state, run the code from this point.
  * Same as _doorchecklock, place this in the action list after `_doorlock`, or it will go to this one first.

$\color{red}{\textsf{Important}}$ There are some issues when using secret doors. See `Known Issues` below.

#### Special Auto Landings

* ``_failedlanding`` If you have a call to a landing and that landing doesn't exist, then it will jump to ``_failedlanding``. See [[Password Input (Basic)|ST-Password-Input-(Basic)]] for an example of this in use.

#### Lock & Key Auto Landings

Requires [[Lock & Key|https://github.com/Saibot393/LocknKey]]. The following landings can be used to differentiate between the different Lock & Key triggers. None of these include the `_` in the front as Saibot did not initially include it.

* `LockuseKey`
* `LockusePasskey`
* `LockusePick`
* `LockuseBreak`
* `LockuseFree`

#### Perceptive Auto Landings

Requires [[Perceptive|https://github.com/Saibot393/perceptive]]. The following landings can be used to differentiate between the different Perceptive trigger conditions. None of these include the `_` in the front as Saibot did not initially include it.

* ``PassiveSpot``
* ``ActiveSpot``


## Stop When Reached in Code

Checking the box will set a stop once the landing is reached via normal action sequencing; any actions following it will not be activated. This will display a black square in the action list after the landing name. This is functionally the same as adding a [[Stop Remaining Actions|MATT-Stop Remaining Actions]] targeting the tile right above the landing.

If the landing is jumped to via a jump or redirect or an auto-landing, the block will not take effect as that is where you're telling the action thread to start from.

The two tiles shown below are functionally the same; the Chat Message will never be reached without a redirect, but the second one has the benefit of being less clicks to get the same effect and slightly less data in your tile.
[[https://github.com/ironmonk88/monks-module-wiki/blob/af3410cf0b41c2d094c38729a989fd65c42e57b0/MATT/Logic/Landing/Stop_When_Reached.png]]


Having this unchecked will also create sub-threads.

[[https://github.com/ironmonk88/monks-module-wiki/blob/ebff94c0871cd5805871d205b186826194c8a6af/MATT/Logic/Landing/Subthreads.png]]



## $\color{red}{\textsf{Known Issues}}$


* Secret doors currently do not trigger when the door is closed, *unless* you have a `_doorsecret` auto-landing, which is intended to run when the door becomes secret/becomes public, not when the door is closed. See [[https://github.com/ironmonk108/monks-active-tiles/issues/828]].


## Notes

* Formerly known as "anchors" prior to release 1.0.85. You may still see these in older videos & instructions.
* Landings will color any actions that will occur as part of their thread when the module setting [[Show Landing Highlight|MATT-Module-Settings#show-landing-highlight]] is active.


# Sample Tiles That Use This Action


* [[Boss Music\|ST-Boss Music]]
* [[Custom Toggle, History Method|ST-Custom Toggle History]]
* [[Don't Break the Ice\|ST-Don't-Break-the-Ice]]
* [[Door w/ Open and Closed Images\|ST-Door with Open and Closed Images]]
* [[Door w/ Open, Closed, and Secret Images\|ST-Door with Open, Closed, and Secret Images]]
* [[Chess Piece Capture\|ST-Chess Piece Capture]]
* [[Clock\|ST-Clock]]
* [[Color Selector (Color Picker)\|ST-Color Selector (Color Picker)]]
* [[Color Selector (Hexcode)\|ST-Color Selector (Hexcode)]]
* [[Footprints\|ST-Footprints]]
* [[Hidden Path\|ST-Hidden Path]]
* [[Image Selector\|ST-Image Selector]]
* [[Keypad\|ST-Keypad]]
* [[Lighthouse\|ST-Lighthouse]]
* [[Motion Activated Door\|ST‐Motion Activated Door]]
* [[Ooze Splitter\|ST-Ooze-Splitter]]
* [[Options Dialog\|ST-Options Dialog]] 
* [[Password Input (Basic)|ST-Password-Input-(Basic)]]
* [[Pressure Plate, Basic On/Off\|ST‐Pressure-Plate-Basic-On-Off]]
* [[Random Gravestone Generator\|ST-Random Gravestone Generator]]
* [[Randomized Actions\|ST-Randomized Actions]]
* [[Reference Player Count\|ST-Reference Player Count]]
* [[Request Roll, Basic Success & Failures\|ST-Request Roll Basic Success and Failures]]
* [[Request Roll, Count Success & Failures\|ST-Request Roll Count Success and Failures]]
* [[Request Roll, Degrees of Success\|ST-Request Roll Degrees of Success]]
* [[Request Roll, Tiered Results\|ST-Request-Roll-Tiered-Results]]
* [[Reset Scene\|ST-Reset Scene]]
* [[Rotation Puzzle, Basic\|ST-Rotation Puzzle Basic]]
* [[Schrödinger's Mimic\|ST-Schrodingers Mimic]]
* [[Shifting Walls\|ST-Shifting Walls]]
* [[Slot Machine (Basic)\|ST-Slot Machine Basic]]
* [[Split the Party Trap\|ST-Split the Party Trap]]
* [[Token Magic FX on Hover\|ST-Token Magic FX on Hover]]
* [[Tooltip (Dialog)\|ST-Tooltip Dialog]]
* [[Trigger Happy\|ST-Trigger Happy]]
* [[UI Button\|ST-UI Button]]

# Page Last Updated
* Foundry 14.364
* MATT 14.01
* Lock & Key 2.0.7
* Perceptive 2.9.4