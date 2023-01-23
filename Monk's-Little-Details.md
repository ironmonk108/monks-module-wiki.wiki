<details><summary>Table of Contents</summary>
<p>

- [[[Monk's Little Details|https://foundryvtt.com/packages/monks-little-details]]](#--monk-s-little-details-https---foundryvttcom-packages-monks-little-details--)
- [Installation](#installation)
- [Usage & Features](#usage---features)
  * [System Changes & Options](#system-changes---options)
    + [Add DnD Statuses](#add-dnd-statuses)
    + [Altered Token Statuses](#altered-token-statuses)
    + [Core CSS Changes](#core-css-changes)
      - [Image Changes](#image-changes)
      - [Scene Compendium Changes](#scene-compendium-changes)
    + [Highlight Status Effects](#highlight-status-effects)
    + [Macro Tabs](#macro-tabs)
    + [Module Management Changes](#module-management-changes)
    + [Move Pause Icon](#move-pause-icon)
    + [Reposition the Collapsed Sidebar Button](#reposition-the-collapsed-sidebar-button)
    + [Right Click to Open Last Actor](#right-click-to-open-last-actor)
    + [Sort Status Effects](#sort-status-effects)
    + [Swap Target and Settings Buttons](#swap-target-and-settings-buttons)
    + [Tool Layer Hotkeys](#tool-layer-hotkeys)
    + [Use DnD 5th Edition Invisible Icon](#use-dnd-5th-edition-invisible-icon)
    + [View Compendium Scene](#view-compendium-scene)
  * [Combat Features](#combat-features)
    + [Automatically Mark Defeated](#automatically-mark-defeated)
    + [Automatically Switch to Combat Tab](#automatically-switch-to-combat-tab)
    + [Auto Scroll Combat Tracker](#auto-scroll-combat-tracker)
    + [Combat Token Highlight](#combat-token-highlight)
    + [Combat Turn Features](#combat-turn-features)
      - [Show Next Up/Your Turn Notification](#show-next-up-your-turn-notification)
      - [Next Turn/Current Turn/New Round Sounds](#next-turn-current-turn-new-round-sounds)
      - [Automatically Clear Targets](#automatically-clear-targets)
        * [Remember Previous Targets](#remember-previous-targets)
      - [Combat Round Messages](#combat-round-messages)
      - [Pan to Combatant](#pan-to-combatant)
      - [Show Token Start](#show-token-start)
    + [Hide Enemies](#hide-enemies)
    + [Prevent Spell Changes](#prevent-spell-changes)
    + [Show Combat Challenge Rating](#show-combat-challenge-rating)
  * [New Features](#new-features)
    + [Bloodsplats](#bloodsplats)
    + [Chat Timer](#chat-timer)
    + [Find My Token](#find-my-token)
    + [Gamemaster Teleport Tokens](#gamemaster-teleport-tokens)
    + [Scene Palette](#scene-palette)
- [Bug Reporting](#bug-reporting)
- [Support](#support)
- [License](#license)

</p>
</details>

# [[Monk's Little Details|https://foundryvtt.com/packages/monks-little-details]]

A module that provides a lot of tiny quality-of-life changes.

# Installation

Install the module via Foundry's Add-on Modules screen.

# Usage & Features

This module contains a great many features; all them can toggled or modified in the module settings.

## System Changes & Options

These all modify core Foundry features or UI.

### Add DnD Statuses

This features adds more conditions commonly used in D&D 5th Edition to the status effects.

### Altered Token Statuses

[[https://github.com/ironmonk88/monks-module-wiki/blob/866188e245f7768e85da0cf119bc837837014b9b/Monks_Little_Details/Altered_Token_HUD_Statuses/Altered_Token_HUD_Statuses.png]]

This features adds names to the statuses so you don't need to remember what status is what. It also adds a ``Clear All`` button at the top that will remove all statuses from that token.

### Core CSS Changes

#### Image Changes

[[https://github.com/ironmonk88/monks-module-wiki/blob/599d62ab9fef74b43d1eebd2e36e1563ca9521d0/Monks_Little_Details/Core_CSS_Changes/Core_CSS_Changes_Compendium.png]]

Changes the images displayed for filepickers & compendiums to contain the image instead of cropping them.

#### Scene Compendium Changes

[[https://github.com/ironmonk88/monks-module-wiki/blob/599d62ab9fef74b43d1eebd2e36e1563ca9521d0/Monks_Little_Details/Core_CSS_Changes/Core_CSS_Changes__Scenes_Compendium.png]]

Changes scene compendiums to match the scene directory styling; the wider image will more closely match the scene preview from the directory.

### Highlight Status Effects

[[https://github.com/ironmonk88/monks-module-wiki/blob/cb8841c5badcaa81661457d05966dd1ce3573924/Monks_Little_Details/Highlight_Status_Effects/Highlight_Status_Effects.png]]

Highlights status effects in the token HUD; if you use colored status effect images you may want to disable this in the module settings.

### Macro Tabs

Hitting the `Tab` key in the macro editor will add an indent instead of tabbing to the next field.

### Module Management Changes

Adds coloring to denote module dependency and availability; and allows clicking on dependencies to scroll to them in the module list.

### Move Pause Icon

Moves the game paused icon to the center of the screen in an attempt to increase visibility and decrease the rate of the question "Why can't I move?".

### Reposition the Collapsed Sidebar Button

Moves the sidebar button when collapsed so it's always in the same general location as it's un-collapsed location.

### Right Click to Open Last Actor

Right-clicking the actor directory will provide slightly different functionality depending on the permission level of the user, instead of popping out the actor directory.

* Gamemaster: Opens the last opened actor sheet.
* Player: Opens the character sheet of their assigned actor.

### Sort Status Effects

Allows you to sort status effects alphabetically in the token HUD in rows, columns, or leave in the default unsorted state.

### Swap Target and Settings Buttons

[[https://github.com/ironmonk88/monks-module-wiki/blob/bc6e3350800272489d987fe166276a5a08fdbab7/Monks_Little_Details/Swap_Buttons/Swap_Buttons.png]]

Moves the target button on the token HUD to the middle and the settings button to the bottom.

### Tool Layer Hotkeys

Adds configurable hotkeys to quickly swap between tools.

### Use DnD 5th Edition Invisible Icon

[[https://github.com/ironmonk88/monks-module-wiki/blob/2e8a6753b60ae857723067922d7c36e5c096dbd7/Monks_Little_Details/Swapped_Invisible_Icon/Swapped_Invisible_Icon.png]]

On the token HUD's show/hide button, this replaces core Foundry's cloaked figure icon with the same icon used for D&D 5th Edition's ``Invisible`` condition.

### View Compendium Scene

Clicking the name of a scene in a compendium will open a preview window of that scene's artwork.

## Combat Features

This section includes features that either change the combat tracker or apply while the tracker is active.

### Automatically Mark Defeated

This feature automatically marks tokens defeated when their HP either reaches 0 or goes negative while the combat tracker is active.

The types of tokens this applies to can be modified in the module settings, or disabled entirely.

### Automatically Switch to Combat Tab

When combat is initiated, automatically switches all players to the combat tab.

### Auto Scroll Combat Tracker

Adjusts the combat tracker so that the current combat is always at the top of the list.

### Combat Token Highlight

[[https://github.com/ironmonk88/monks-module-wiki/blob/5f8d23cfad08eb5fa586a5ca5a7b4e793d643c4d/Monks_Little_Details/Combat_Token_Highlight/Combat_Token_Highlight_Example.gif]]

Displays a customizable token underneath the token whose turn it is in the combat tracker. The image used and animation can be customized in the module settings, as well as individually per token on the token configuration window.

### Combat Turn Features

These features all specifically apply to combat turns starting or ending.

#### Show Next Up/Your Turn Notification

Sends a notification to a player when their turn is up next or starting.

#### Next Turn/Current Turn/New Round Sounds

Plays a sound for a player when their turn is up next or starting.

#### Automatically Clear Targets

Clears a player's targets when their turn ends.

##### Remember Previous Targets

Restores the previously cleared targets when a player's turn starts.

#### Combat Round Messages

Adds a chat message to make tracking which round chat cards were created in easier.

#### Pan to Combatant

If enabled, the GM's screen will pan to each combatant as their turn starts.

#### Show Token Start

[[https://github.com/ironmonk88/monks-module-wiki/blob/a4b12581482df3edf89672b5805e3df62d340fb5/Monks_Little_Details/Show_Token_Start/Show_Token_Start.gif]]

When enabled, this will leave a "ghost" behind where the token started their turn. The ghost will disappear when their turn ends.

### Hide Enemies

Hides enemies in the combat tracker until either combat has started, or until they've had their first turn.

### Prevent Spell Changes

This prevents prepared spells from being changed while a token is in the combat tracker. Please note, this checks whether combat is started on any scene, not just the active one.

### Show Combat Challenge Rating

[[https://github.com/ironmonk88/monks-module-wiki/blob/d857d5b44bea4221429ab81f23590823a94a0a4c/Monks_Little_Details/Show_Combat_CR/Show_Combat_CR.png]]

Displays an approximate challenge rating at the top of the combat tracker.

D&D 5th Edition & Pathfinder 2nd Edition only.

## New Features

Brand new features that don't modify existing Foundry functions or require combat.

### Bloodsplats

[[https://github.com/ironmonk88/monks-module-wiki/blob/bc63ce96552782f4f75401c895a46a9586693b86/Monks_Little_Details/Bloodsplats/Bloodsplats_Example.gif]]

When an NPC is killed, replaces the skull with a bloodsplat and an optional token fading.

Bloodsplat color can adjusted globally in the module settings, and individually on the token configuration window. Use ``transparent`` to hide the bloodsplat on a specific token.

### Chat Timer

[[https://github.com/ironmonk88/monks-module-wiki/blob/195b4b03f5e611f49658ff89973f98b0b2c5d9f0/Monks_Little_Details/Chat_Timer/Chat_Timer_Example.gif]]

This feature also requires [[Library: Chat Commands|https://foundryvtt.com/packages/_chatcommands]] installed.

Allows ``/timer`` to be used as a chat command; this will produce a countdown timer in the chat window.
* ``/timer 5`` will produce a timer that counts up.
* ``/timer -5`` will produce a timer that counts down.
* ``/timer 5 Flavor`` will add flavor text to the timer that appears when it starts.
* ``/timer 5 (Followup)`` will add follow up text that appears when the timer ends.
* ``/timer 5 Flavor (Followup)`` will add both sets of text to the timer. Flavor text will appear once when the timer starts and again when the follow up appears.

This also adds the [[Chat Timer|MATT-Chat Timer]] action to [[Monk's Active Tile Triggers]].

### Find My Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/9234745de69af8859b20d53fe8d33045a5516af8/Monks_Little_Details/Find_My_Token/Find_My_Token.png]]

Adds a button on the token tools side; clicking the button works slightly differently depending on the permission level of the user.

* Gamemaster: Cycles the GM's currently selected token through all tokens on the scene.
* Player: Selects their currently assigned token and pans the canvas to it. 

### Gamemaster Teleport Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/8d2cad868d8660426fb55978df498fd6aa7d632b/Monks_Little_Details/GM_Teleport_Tokens/GM_Teleport_Tokens.gif]]

Adds a hotkey (default `M`) so the Gamemaster can teleport tokens around the scene without revealing the fog of war between.

### Scene Palette

[[https://github.com/ironmonk88/monks-module-wiki/blob/f03b0c1a4cb105b424c5d2ae75256462b3b1b59f/Monks_Little_Details/Scene_Palette/Scene_Palette_Example.gif]]

Adds this button to the scene configuration window; when it runs, it will pick the top 5 most dominant colors of that scene and let you set the scene's background color to one of those; calculating the colors may take several seconds depending on the size of the scene.

# Bug Reporting

Please feel free to contact me on Discord if you have any questions or concerns. ironmonk88#4075

If submitting a ticket, please do so on this module's GitHub [[here|https://github.com/ironmonk88/monks-little-details]].

# Support

If you feel like being generous, stop by my <a href="https://www.patreon.com/ironmonk">patreon</a>.

Or [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/R6R7BH5MT)

Not necessary but definitely appreciated.

# License
This Foundry VTT module, written by Ironmonk, is licensed under [GNU GPLv3.0](https://www.gnu.org/licenses/gpl-3.0.en.html), supplemented by [Commons Clause](https://commonsclause.com/).

This work is licensed under Foundry Virtual Tabletop [EULA - Limited License Agreement for module development v 0.1.6](http://foundryvtt.com/pages/license.html).