# [[Monk's Enhanced Journals|https://foundryvtt.com/packages/monks-enhanced-journal]]

# Installation

Install the module via Foundry's Add-on Modules screen. 

# Features

This module adds a variety of journal related quality-of-life features as well as several new and specialized journal types.

## Additional Fonts

This module comes with additional fonts for styling your journals.

## Background Music

[[https://github.com/ironmonk88/monks-module-wiki/blob/0fbc7c6231ec6ee878bd653716756ca83bc82a2e/Monks_Enhanced_Journal/Background_Music/Background_Music_Icon.png]]

Pressing this button will bring up a filepicker; here you can add a sound file and adjust options for it. If auto-play is enabled, the sound will play for a player whenever they have that journal open.

The sound can be toggled on and off using this button that will appear if a sound has been added.

This feature uses the Interface volume by default; if [[Monk's Sound Enhancements]] is installed, it instead uses the Sound Effects volume provided.

[[https://github.com/ironmonk88/monks-module-wiki/blob/0fbc7c6231ec6ee878bd653716756ca83bc82a2e/Monks_Enhanced_Journal/Background_Music/Background_Music_Toggle.png]]

## Bookmarks Bar

[[https://github.com/ironmonk88/monks-module-wiki/blob/421e9faa4d6613e4f2289af624a23bd63258d158/Monks_Enhanced_Journal/Bookmarks_Bar/Bookmarks_Bar.png]]

Adds a bookmarks tab across the top of the journal window; clicking the star will favorite the tab you're viewing. To un-favorite it, right-click the bookmark and delete it.

The bookmarks bar can be toggled in the module settings.

## Custom Currency

Modifies the currencies shown in the [[Shop|MEJ-Shop]] journals to match to pre-existing datapaths. Please note, this does not modify character sheets or system currencies, you will need to use either a system provided tool, another module, or a world script to actually set up the currencies in your world.

* [[Custom D&D 5E|https://foundryvtt.com/packages/custom-dnd5e]] is one module that allows the modification of currency.

## Dynamic Fonts

[[https://github.com/ironmonk88/monks-module-wiki/blob/9c021548364ad3816400e1685462b8f1b1b9d8e0/Monks_Enhanced_Journal/Dynamic_Fonts/Dynamic_Fonts.png]]

To use fonts that scale with Foundry's core font sizes, you will need to format them as `dynamic fonts` in the menu.

### Easy Journal Macros

Just drag a journal from the directory to the macro hotbar to create a macro to open that journal.

## Find Note

[[https://github.com/ironmonk88/monks-module-wiki/blob/2433ab66addb2517223d9eb74050bded01f6eade/Monks_Enhanced_Journal/Jump_to_Pin/Jump_to_Pin.gif]]

Clicking the `Jump to Pin` button will pan the scene canvas to a note pin on the scene belonging to that journal.

[[https://github.com/ironmonk88/monks-module-wiki/blob/4bc1fb5e37b3ee45c9ca18063ac62ea09543e43f/Monks_Enhanced_Journal/Jump_to_Pin/Jump_to_Pin_Button.png]]

## Forward & Backwards Buttons

[[https://github.com/ironmonk88/monks-module-wiki/blob/94b2823c57f8f71a178b52f1153f074ad5e92316/Monks_Enhanced_Journal/Forwards_Backwards_Buttons/Forwards_Backwards_Buttons.png]]

Adds buttons to move to the previous or next journal in the journal directory on the left and right sides of the window respectively. 

## Hide Inline Links

Hides inline links to any documents the viewing player doesn't have access to.

This can be toggled in the module settings.

## Hide Notes from Note HUD

[[https://github.com/ironmonk88/monks-module-wiki/blob/41683aa856d07dc0d0d9efbf0bd4fbbb07b7f7ba/Monks_Enhanced_Journal/Hide_Notes_from_Notes_HUD/Hide_Notes_from_Notes_HUD.png]]

Adds a toggle button on a note's HUD to show or hide it from the players; it does this by toggling permission levels of the associated journal.

## Inline Roll Requests

This feature requires [[Monk's Tokenbar]] installed and active.

Roll buttons can be added to text using the following syntax:

* Normal roll - `@Request[perception dc:15 silent fastForward rollmode:selfroll]{flavor text}`
* Contested roll - `@Contested[strength strength silent fastForward rollmode:selfroll]{flavor text}`

`silent` skips the request dialog, while `fastForward` auto-rolls.

## Inline Link Styling

[[https://github.com/ironmonk88/monks-module-wiki/blob/b23b0cf7dffe625e76f01cdb3faaa30e03686df2/Monks_Enhanced_Journal/Inline_Style_Links/Inline_Style_Links.png]]

Provides several options to re-style links.

## Monk's Active Tile Triggers Integration

Having Enhanced Journal installed adds new functionality related to the new journal types to [[MATT|Monk's Active Tile Triggers]].

* [[Change Quest Status|MATT-Change Quest Status]]
* [[Select Monsters From Encounter|MATT-Select Monsters From Encounter]]
* [[Start Encounter|MATT-Start Encounter]]

## Page Anchor

Adds a field to canvas notes to jump to a specific section of text when the note is opened.

## Right-Click Context Menu

[[https://github.com/ironmonk88/monks-module-wiki/blob/b352ff133ff20c98fb569d6d69265c6036b01619/Monks_Enhanced_Journal/Right_Click_Context_Menu/Right_Click_Context_Menu.png]]

By selecting a section of text within an Enhanced Journal, you can right-click that text to either send it to the chat window as a chat message, or extract it to a new journal entry. Extracting it will create a new journal named `Extracted Journal Entry` along with of all of the extracted text.

## Quest Tracker

[[https://github.com/ironmonk88/monks-module-wiki/blob/12ae62f80c250fd63b8eff1dcc3cd896655242c2/Monks_Enhanced_Journal/Quest/Quest_Objectives_Tracker.png]]

Displays any [[Quests|MEJ-Quest]] and associated objects in your world. Visibility of the tracker can be modified in the module settings, and can be toggled with this button on the notes tool.

[[https://github.com/ironmonk88/monks-module-wiki/blob/12ae62f80c250fd63b8eff1dcc3cd896655242c2/Monks_Enhanced_Journal/Quest/Quest_Objectives_Button.png]]

## Quick Open Last Journal

Changes the action of right-clicking on the journal directory tab; now it will open the last viewed journal.

## Searchbar

[[https://github.com/ironmonk88/monks-module-wiki/blob/7efcfe9e254e2139e9692004ef3c254b3f5234a8/Monks_Enhanced_Journal/Searchbar/Searchbar.png]]

Adds a searchbar to the top of most journal types.

## Show as Chat Bubble

Adds a toggle to the note configuration window; when enabled, a player right-clicking a note that they have `Limited` permission to view will display the contents of the journal inside a chat bubble on the note.

## Show to Chat

Adds the option on the `Show to Players` window to send journal images to the chat window.

## Show Player Permissions

[[https://github.com/ironmonk88/monks-module-wiki/blob/e0c50843d666b19a1dd8dce5f6887d1ee166fb80/Monks_Enhanced_Journal/Show_Player_Permissions/Show_Player_Permissions_01.png]]

Adds icons in the journals directory & on journal sub-pages indicating which players can view that journal; the icons will use the first letter of the user's name and their player color. The group icon represents a journal that has had it's global permission level adjusted.

[[https://github.com/ironmonk88/monks-module-wiki/blob/740f7a50e00fdc6301c14c6e59a5e3373e9b4c3f/Monks_Enhanced_Journal/Show_Player_Permissions/Show_Player_Permissions_02.png]]

## Sidebar

[[https://github.com/ironmonk88/monks-module-wiki/blob/40753cf9c9dec4184e05eba6f2c34034a5e786ed/Monks_Enhanced_Journal/Enhanced_Sidebar/Enhanced_Sidebar.png]]

Adds a collapsible sidebar to the journal window that will keep your journal directory a little closer to your working area.

## Tabs Bar

[[https://github.com/ironmonk88/monks-module-wiki/blob/470adc766b32f07c2f5844e32a6424ca1de703ef/Monks_Enhanced_Journal/Tabs_Bar/Tabs_Bar.png]]

Adds tabs across the top of the journal window; opening a blank tab with the `+` button will make the next journal you open from the directory open in that tab.

* Journals can be dragged directly to the tab bar to open them.
* Tabs can be dragged & dropped to reorder them.
* `Alt + Click` to open a tab outside the MEJ browser.
* `Shift + Click` to quickly close a tab.


### Actor Tab

$\color{Red}{\textsf{This feature has been removed due to v13 making it impossible to do.}}$

~~By dragging an actor onto a blank tab, it will add that actor to the journal window if you need to reference it during encounters.~~

~Not available in all systems.~

* D&D 5th Edition.

## Token Dialog

[[https://github.com/ironmonk88/monks-module-wiki/blob/7825b6c8d0fdd4e33ea24cabb1519a3bab427838/Monks_Enhanced_Journal/Token_Dialog/Token_Dialog_Example.gif]]

By putting text inside a [[List|MEJ-List]], or just a regular journal with dialog options in a bullet list, tokens can display random sayings when they're clicked on. 

Add a journal to a token by using the dropdown on the token configuration window.

## New Journal Types

Monk's Enhanced Journals adds the following types of journals; these are in addition to the core journal types and do not replace them.

These journal types can be converted to another type by clicking the clipboard icon in the upper-right; any shared fields will have their data transferred, and unshared data will remain but will be hidden.

### Single Sheet

* [[Encounter|MEJ-Encounter]]
* [[Event|MEJ-Event]]
* [[Journal Entry|MEJ-Journal Entry]] (Single page)
* [[Loot|MEJ-Loot]]
* [[Organization|MEJ-Organization]]
* [[Person|MEJ-Person]]
* [[Picture|MEJ-Picture]]
* [[Place|MEJ-Place]]
* [[Point of Interest|MEJ-Point of Interest]]
* [[Quest|MEJ-Quest]]
* [[Shop|MEJ-Shop]]
* [[Slideshow|MEJ-Slideshow]]

### Lists

* [[List|MEJ-List]]
* [[Checklist|MEJ-Checklist]]
* [[Progress|MEJ-Progress]]
* [[Poll|MEJ-Poll]]

### Enhanced Journal Tabs

These additional tabs are available for various journal types.
* [[Description|MEJ-Description]]
* [[Details|MEJ-Details]]
* [[Notes|MEJ-Notes]]
* [[Offerings|MEJ-Offerings]]
* [[Relationships, Shops, and Townsfolk|MEJ-Relationships Shops and Townsfolk]]

## Misc Notes

* `Shift + Click` to clear saved images from the various journals types.
* `Alt + Click` to open a journal in the core journal UI.
* `game.MonksEnhancedJournal.openJournalEntry(game.journal.getName("Special Documents TOC"))` opens a journal inside the MEJ window.

# Bug Reporting

Please feel free to contact me on Discord if you have any questions or concerns. ironmonk88#4075

If submitting a ticket, please do so on this module's GitHub [[here|https://github.com/ironmonk88/monks-enhanced-journal/issues]].

# License
This Foundry VTT module, written by Ironmonk, is licensed under [GNU GPLv3.0](https://www.gnu.org/licenses/gpl-3.0.en.html), supplemented by [Commons Clause](https://commonsclause.com/).

This work is licensed under Foundry Virtual Tabletop [EULA - Limited License Agreement for module development v 0.1.6](http://foundryvtt.com/pages/license.html).