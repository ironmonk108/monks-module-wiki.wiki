# [[Monks Tokenbar|https://foundryvtt.com/packages/monks-tokenbar]]

Adds a token bar to show the current player tokens that are available on the current scene

# Installation

Install the module via Foundry's Add-on Modules screen.

# Tokenbar Features

## Attributes

The attributes shown in the tokenbar can be modified in the module settings.

* The datapath is trimmed, you just need the attribute code.
* You can use math in the attribute fields; `[[spells.spell1+spells.spell2+spells.spell3+spells.spell4+spells.spell5+spells.spell6+spells.spell7+spells.spell8+spells.spell9]]` will show how many total spell slots the tokens have for example (D&D 5th Edition).

# Additional Features

## Assign XP

## Convert to Lootable

## Limit Token Movement

Tokenbar has an option for preventing all tokens or specific ones from moving while the game is unpaused.

* `Free Movement`: Tokens can move normally.
* `Combat Turn`: Tokens can only move when its their turn in the combat tracker. Player controllable npc tokens can be set in the module settings to share their owner's turn.
* `No Movement`: Players cannot move tokens at all. The Gamemsater can `Alt+click` on a token to give that token free movement.

## Request Roll

### Chat Card Out

[[https://github.com/ironmonk88/monks-module-wiki/blob/6d75c0df1bc17aad1b769de962ebf4944dbe4d06/Monks_Tokenbar/Request_Roll/Request_Roll_Card_Popout.png]]

The chat cards created by requesting a roll can be right-clicked to pop them out for easier tracking.

### Roll Modes

* `Public Roll` will show everyone who is involved and their rolls.
* `Public Roll, Results Hidden` will show the player and everyone else involved but will only reveal their own roll/success.
* `Private Roll, Results Hidden` will only show the player that they're involved, but they won't be able to see the result.
* `Self Roll` won't show the players at all. The GM will have to roll the dice themselves.

### Contested Rolls

Clicking on the contested roll button will open a dialog to facilitate a contested roll. 
* If one token is selected and another token is targeted, both of those tokens will be added to the request.
* If just one token is selected and nothing is targeted, the next token selected will be added to the request.
* If two tokens are selected, both of them will be added to the request.

Clicking request will add a chat message and prompt players to roll the contested roll requested. After both partied have rolled it will show which one won the contested roll.

[[https://github.com/ironmonk88/monks-module-wiki/blob/c771063a18e99009821cdc76139f26d4d0dc7d64/Monks_Tokenbar/Request_Roll/Request_Contested_Roll.png]]

### Multiple Choice Requests

You can hold the `CTRL` key and click multiple skills to request a choice from among them; the player will get the dialog to choose once they click the dice in the chat card.

[[https://github.com/ironmonk88/monks-module-wiki/blob/c771063a18e99009821cdc76139f26d4d0dc7d64/Monks_Tokenbar/Request_Roll/Request_Roll_Multi_Skill.gif]]

# Bug Reporting

Please feel free to contact me on Discord if you have any questions or concerns. ironmonk88#4075

If submitting a ticket, please do so on this module's GitHub [[here|https://github.com/ironmonk88/monks-tokenbar]].

# Support

If you feel like being generous, stop by my <a href="https://www.patreon.com/ironmonk">patreon</a>.

Or [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/R6R7BH5MT)

Not necessary but definitely appreciated.

# License
This Foundry VTT module, written by Ironmonk, is licensed under [GNU GPLv3.0](https://www.gnu.org/licenses/gpl-3.0.en.html), supplemented by [Commons Clause](https://commonsclause.com/).

This work is licensed under Foundry Virtual Tabletop [EULA - Limited License Agreement for module development v 0.1.6](http://foundryvtt.com/pages/license.html).