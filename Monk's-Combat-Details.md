# [[Monk's Combat Details|https://github.com/ironmonk88/monks-combat-details]]

An add-on module for Foundry VTT that provides various combat related options.

# Installation

Install the module via Foundry's Add-on Modules screen.

# Usage & Current Features

When an Monster is killed, show it as a blood splat rather than the icon. I find this eliminates a bit of clutter on the screen and makes it easier to see what's going on. Player characters still show with the skull.

## Automatically Mark Defeated

This feature automatically marks tokens defeated when their HP either reaches 0 or goes negative while the combat tracker is active.

The types of tokens this applies to can be modified in the module settings, or disabled entirely.

## Automatically Switch to Combat Tab

When combat is initiated, automatically switches all players to the combat tab.

## Auto-Scroll Combat Tracker

If your combat tracker has too many tokens added to the point it has a scroll bar, this setting automatically scrolls it so the current token is always visible.

## Combat Turn Features

These features all specifically apply to combat turns starting or ending.

### Show Next Up/Your Turn Notification

Sends a notification to a player when their turn is up next or starting.

### Next Turn/Current Turn/New Round Sounds

Plays a sound for a player when their turn is up next or starting.

### Automatically Clear Targets

Clears a player's targets when their turn ends.

#### Remember Previous Targets

Restores the previously cleared targets when a player's turn starts.

### Combat Round Messages

Adds a chat message to make tracking which round chat cards were created in easier.

### Pan to Combatant

If enabled, the GM's screen will pan to each combatant as their turn starts.

## Show Encounter Challenge Rating

[[https://github.com/ironmonk88/monks-module-wiki/blob/d857d5b44bea4221429ab81f23590823a94a0a4c/Monks_Little_Details/Show_Combat_CR/Show_Combat_CR.png]]

Displays an approximate challenge rating at the top of the combat tracker.

D&D 5th Edition & Pathfinder 2nd Edition only.

## Show Token Start

[[https://github.com/ironmonk88/monks-module-wiki/blob/a4b12581482df3edf89672b5805e3df62d340fb5/Monks_Little_Details/Show_Token_Start/Show_Token_Start.gif]]

When enabled, this will leave a "ghost" behind where the token started their turn. The ghost will disappear when their turn ends.

## Hide Enemies

Hides enemies in the combat tracker until either combat has started, or until they've had their first turn.

## Prevent Spell Changes

This prevents prepared spells from being changed while a token is in the combat tracker. Please note, this checks whether combat is started on any scene, not just the active one.


# Bug Reporting

Please feel free to contact me on Discord if you have any questions or concerns. ironmonk88#4075

If submitting a ticket, please do so on this module's GitHub [[here|https://github.com/ironmonk88/monks-combat-details]].

# Support

If you feel like being generous, stop by my <a href="https://www.patreon.com/ironmonk">patreon</a>.

Or [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/R6R7BH5MT)

Not necessary but definitely appreciated.

# License
This Foundry VTT module, written by Ironmonk, is licensed under [GNU GPLv3.0](https://www.gnu.org/licenses/gpl-3.0.en.html), supplemented by [Commons Clause](https://commonsclause.com/).

This work is licensed under Foundry Virtual Tabletop [EULA - Limited License Agreement for module development v 0.1.6](http://foundryvtt.com/pages/license.html).